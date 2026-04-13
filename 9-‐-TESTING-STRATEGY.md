# Testing Strategy

This page documents every layer of testing used on the project, how the
different test types complement each other, how they are executed, and how
the project addresses its three non-functional requirements.

## Contents

1. Overview of the test pyramid
2. Unit testing
3. Component / integration testing
4. Functional testing
5. Acceptance testing
6. Non-functional testing
7. Coverage
8. Running the tests
9. Continuous integration

---

## 1. Overview of the test pyramid

| Layer | Scope | Framework | Location | Runs in CI |
|-------|-------|-----------|----------|------------|
| Unit | Single class / pure function | JUnit 5 + Mockito + MockK | `app/src/test/` | Yes |
| Component | A class together with its direct collaborators (mocked Firestore / SMTP) | JUnit 5 + Mockito | `app/src/test/` | Yes |
| Functional (UI) | A single Activity / screen, isolated with Espresso | Espresso | `app/src/androidTest/` | Yes (emulator job) |
| Acceptance | A full functional requirement end-to-end against the live Firebase project | Espresso | `app/src/androidTest/.../acceptance/` | Yes (emulator job) |
| Non-functional | Concurrency safety, cloud availability, UI simplicity | JUnit 5 + architecture + GIFs | Mixed | Yes |

The pyramid is intentionally bottom-heavy: fast, deterministic unit and
component tests do most of the defect catching, and the Espresso layer is
reserved for behaviour that only makes sense on a real Android runtime.

---

## 2. Unit testing

Unit tests run on the JVM (no emulator), are written in **JUnit 5**, and follow
an Arrange / Act / Assert pattern with `@Nested` classes grouping related cases.

### Coverage by package

| Package | Test files | What they cover |
|---------|------------|-----------------|
| `utils` | `ValidatorTest.kt` | Email / password / phone / capacity validation rules |
| `events` | `EventTest.java`, `EventFilterTest.java`, `ReservationStatusTest.java` | `Event` model, pure `EventFilter` query logic, `ReservationStatus` enum |
| `reservation` | `ReservationTest.java`, `ReservationCalculatorTest.java` | `Reservation` data model + capacity / seat math |
| `database` | `RegistrationDBTest.kt` | `RegistrationDB` happy / error paths with a mocked `FirebaseAuth` |
| `data` | `UserRepositoryTest.kt` | CRUD wrapper over Firestore with mocked collection references |
| `confirmation` | `ConfirmationManagerTest.kt`, `EmailServiceTest.kt`, `SmsNotifyTest.kt` | Confirmation dispatch, SMTP wrapper, SMS wrapper |

### Conventions

- Test names use backticks: `` `function should behaviour when condition` ``
- Mockito is used for Java-side collaborators; MockK is used for Kotlin-only classes
- Assertions use `org.junit.jupiter.api.Assertions` (and Google Truth where it is already on the classpath)
- `@ParameterizedTest` is used whenever a rule applies over a table of inputs

---

## 3. Component / integration testing

Some units of behaviour only make sense when a class is wired up with its
direct collaborators. These tests still run on the JVM but exercise a full
collaboration — typically a repository together with a mocked Firestore
client — so they catch bugs that pure unit tests cannot.

| Test file | Collaboration exercised |
|-----------|--------------------------|
| `EventRepositoryTest.java` | `EventRepository` + mocked `FirebaseFirestore` query pipeline, covering success, empty-result, and failure listeners |
| `ReservationRepositoryTest.java` | `ReservationRepository.bookEvent`, `cancelReservation`, `cancelAllReservationsForEvent` including the **transaction bodies** — success, sold-out, already-booked, cancellation-of-inactive, and batch paths |
| `FirestoreSeederTest.kt` | Seeder that writes the 8 sample events on first launch, against a mocked Firestore |
| `ConfirmationManagerTest.kt` | Dispatch of email + SMS through the confirmation manager with both notifiers mocked |

These component tests are the workhorse of the suite for the booking domain:
they are the reason we have confidence that the Firestore transaction used by
`ReservationRepository.bookEvent` behaves correctly across the success, sold-out,
already-booked, and cancellation branches.

---

## 4. Functional (UI) testing

Functional tests live in `app/src/androidTest/` and exercise a single Activity
in isolation using Espresso. They verify that the view hierarchy, view bindings,
and click handlers for one screen at a time behave as specified.

| Test file | Screen under test |
|-----------|-------------------|
| `LogInActivityEspressoTest.kt` | Login form validation + button state |
| `SignUpActivityEspressoTest.kt` | Sign-up form and field-level validation |
| `MainPageActivityEspressoTest.kt` | Customer landing page |
| `AdminPageActivityEspressoTest.kt`, `AdminPreviewEspressoTest.kt`, `AdminProfileTintEspressoTest.kt` | Admin landing page + preview + theming |
| `AddEventActivityEspressoTest.kt`, `EditEventActivityEspressoTest.kt` | Admin add / edit event forms |
| `MyTicketsActivityTest.kt` | Customer "My Tickets" list |
| `ProfileActivityTest.kt` | Profile screen |
| `events/*EspressoTest.kt` | Event-list screen interactions (chips, recycler) |

Because these tests target a single screen, they are much faster and more
stable than acceptance tests; they catch binding-level regressions that full
end-to-end flows would only surface accidentally.

---

## 5. Acceptance testing

Acceptance tests exercise each functional requirement **end-to-end on a real
device / emulator** against the production Firebase backend. Every test is
backed by an automated Espresso test in
`app/src/androidTest/java/com/example/soen345_winter2026/acceptance/`
and has a demo GIF attached as a comment on its tracking issue.

**Credentials used by the tests**

| Role | Email | Password |
|------|-------|----------|
| Customer | `loco.hlm2008@gmail.com` | `Soen345@` |
| Admin / event organizer | `admin1@gmail.com` | `Soen345@` |

**Running a single acceptance test locally**

```bash
./gradlew :app:connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=com.example.soen345_winter2026.acceptance.AC06_AdminAddEventTest
```

### Customer acceptance tests

| ID | Requirement | Espresso test | Tracking issue (GIF attached) |
|----|-------------|----------------|--------------------------------|
| AC01 | Register via email or phone | `AC01_CustomerRegisterTest.kt` | [#121](https://github.com/Steven01231/SOEN345-Winter2026/issues/121) |
| AC02 | View a list of available events | `AC02_CustomerViewEventsTest.kt` | [#122](https://github.com/Steven01231/SOEN345-Winter2026/issues/122) |
| AC03 | Search and filter events by category, keyword | `AC03_CustomerSearchFilterTest.kt` | [#123](https://github.com/Steven01231/SOEN345-Winter2026/issues/123) |
| AC04 | Cancel a reservation | `AC04_CustomerCancelReservationTest.kt` | [#124](https://github.com/Steven01231/SOEN345-Winter2026/issues/124) |
| AC05 | Receive confirmation by email (SMS path also works but requires a real device with a SIM card) | `AC05_CustomerEmailConfirmationTest.kt` | [#125](https://github.com/Steven01231/SOEN345-Winter2026/issues/125) |

### Administrator acceptance tests

| ID | Requirement | Espresso test | Tracking issue (GIF attached) |
|----|-------------|----------------|--------------------------------|
| AC06 | Add a new event | `AC06_AdminAddEventTest.kt` | [#126](https://github.com/Steven01231/SOEN345-Winter2026/issues/126) |
| AC07 | Edit an existing event | `AC07_AdminEditEventTest.kt` | [#127](https://github.com/Steven01231/SOEN345-Winter2026/issues/127) |
| AC08 | Cancel an event | `AC08_AdminCancelEventTest.kt` | [#128](https://github.com/Steven01231/SOEN345-Winter2026/issues/128) |

### Notes on the email / SMS confirmation requirement

The application dispatches both email (via `ConfirmationManager` → `EmailNotify`) and SMS
(via `SmsNotify`) on a successful booking. The automated acceptance test (`AC05`) only
verifies the **email** path because:

- Email delivery works over Wi-Fi on the emulator used in CI.
- SMS requires a physical Android device with an active SIM card; it cannot be exercised
  automatically on the emulator. The attached GIF on #125 was recorded on the emulator and
  shows the email path; a manual verification on a real device covers the SMS path.

### Screenshots of the email confirmation


<img width="1849" height="459" alt="Screenshot 2026-04-13 at 5 45 56 PM" src="https://github.com/user-attachments/assets/de94b996-47d2-4ca6-a65f-5d167d09b88f" />


---

## 6. Non-functional testing

The project tracks three non-functional requirements. Each one is validated by
the most appropriate evidence available — sometimes an automated test, sometimes
an architectural guarantee, sometimes the acceptance suite itself.

### NFR (a) — Support concurrent users without performance degradation

The booking flow is the only place where concurrent users can corrupt state
(two customers racing for the last seat). Correctness under contention is
enforced in production by a **Firestore transaction** inside
`ReservationRepository.bookEvent`, which atomically checks seat availability,
decrements `availableSeats`, and writes the reservation document.

This contract is validated by a dedicated JUnit 5 suite,
`ReservationConcurrencyTest.java`, which models the transactional
check-and-decrement semantics and runs it under contention:

| Test | What it proves |
|------|----------------|
| `lastSeat_exactlyOneWinner` | 50 threads race for a single seat — exactly one succeeds, 49 are rejected, counter lands at 0 |
| `limitedSeats_neverOversold` | 200 concurrent bookers against 10 seats — exactly 10 bookings succeed |
| `sameUserDuplicate_onlyOneSucceeds` | 32 parallel attempts by the same user on the same event — only one succeeds |

Raw throughput is delegated to Firestore, which auto-scales reads and writes
independently of the client, so the meaningful project-level guarantee is the
no-oversell / no-double-book invariant that the suite above asserts.

*Screenshot evidence: `ReservationConcurrencyTest` passing locally
<img width="1849" height="1030" alt="Screenshot 2026-04-13 at 6 13 53 PM" src="https://github.com/user-attachments/assets/c6d560ea-ea10-46de-9e86-727c25e4fe3a" />
 .*

### NFR (b) — Cloud-based system with high availability

The application has **no self-hosted backend**. All persistence and
authentication are delegated to Firebase — specifically **Cloud Firestore**
and **Firebase Auth** — which provide multi-region replication, automatic
failover, and a documented uptime SLA managed by Google. High availability is
therefore an architectural property of the chosen platform rather than an
application-level concern.

Continuous validation of the cloud path is provided by the acceptance suite:
AC01–AC08 run against the **live Firebase project** on every push via the
`instrumented-tests` CI job, so any real outage of the cloud backend would
immediately turn the pipeline red.

*Evidence: successful runs of AC01–AC08 on CI, `google-services.json` committed,
and the architecture diagram on the System Overview page.*

### NFR (c) — Simple and user-friendly UI

UI simplicity is demonstrated by the acceptance tests themselves: each of the
eight functional requirements is completed in a short, linear sequence of
interactions using standard Material components (chips, RecyclerView,
AlertDialog). The tap-count per task, derived directly from the Espresso
acceptance tests, is:

| Task | User actions |
|------|--------------|
| Register (AC01) | 5 fields + 1 tap |
| Log in | 2 fields + 1 tap |
| Browse events (AC02) | 0 taps (landing screen) |
| Filter by category (AC03) | 1 tap |
| Search by keyword (AC03) | 1 field |
| Book a ticket (AC05) | 1 tap + 1 dismiss |
| Cancel a reservation (AC04) | 2 taps |
| Admin add event (AC06) | 6 fields + 2 taps |
| Admin edit event (AC07) | 1 tap + 1 field + 1 tap |
| Admin cancel event (AC08) | 2 taps |

Every primary user task completes in ≤6 interactions. Visual evidence of each
flow is attached to the AC tracking issues (#121–#128) as a recorded GIF.

---

## 7. Coverage

Code coverage is measured by **JaCoCo** on unit + component tests only (UI and
acceptance tests are excluded by design because they do not produce stable
offline coverage data and would pollute the metric).

```bash
./gradlew jacocoTestReport
# Output: app/build/reports/jacoco/jacocoTestReport/html/index.html
```

Exclusions: `R.class`, `BuildConfig`, `Manifest`, generated `databinding`
classes, and the test sources themselves.

In addition to JaCoCo, the project runs a **SonarCloud** analysis on every
push to `master`. SonarCloud is configured to analyse `src/main` only (UI
tests are excluded for the same reason as above) and enforces the default
"Sonar Way" quality gate on new code.

*Screenshot evidence: SonarCloud quality gate passing.*
<img width="1614" height="869" alt="Screenshot 2026-04-13 at 7 50 15 PM" src="https://github.com/user-attachments/assets/ccc60983-e318-4b4e-879b-327cde304536" />

---

## 8. Running the tests

```bash
# Unit + component tests (fast, JVM only)
./gradlew testDebugUnitTest

# Coverage report
./gradlew jacocoTestReport
# open app/build/reports/jacoco/jacocoTestReport/html/index.html

# Functional + acceptance tests (requires an emulator or device)
./gradlew connectedDebugAndroidTest

# A single acceptance test
./gradlew :app:connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=com.example.soen345_winter2026.acceptance.AC06_AdminAddEventTest

# The concurrency NFR suite
./gradlew testDebugUnitTest --tests 'com.example.soen345_winter2026.events.ReservationConcurrencyTest'
```

---

## 9. Continuous integration

GitHub Actions workflow: `.github/workflows/android-ci.yml`.

| Job | Runs | Produces |
|-----|------|----------|
| `build-and-test` | Assemble debug APK, run unit + component tests, JaCoCo report, SonarCloud analysis | Coverage + quality gate |
| `instrumented-tests` | Spins up an Android emulator (API 29, x86_64) via `reactivecircus/android-emulator-runner@v2`, runs all `connectedDebugAndroidTest` tests including AC01–AC08 | Acceptance + functional UI evidence |

Triggers: push to `master` / `develop` and PRs targeting `master`.

Required secrets: `GOOGLE_SERVICES_JSON`, `SONAR_TOKEN`.
