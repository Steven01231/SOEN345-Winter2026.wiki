* Unit testing

* Integration testing

* Test cases table

* Coverage

* Acceptance testing

---

## Acceptance Testing

Acceptance tests exercise each functional requirement end-to-end on a real device
against the production Firebase backend. Every test is backed by an automated
Espresso test in `app/src/androidTest/java/com/example/soen345_winter2026/acceptance/`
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
| AC03 | Search and filter events by category, keyword (date/location pickers not yet in UI) | `AC03_CustomerSearchFilterTest.kt` | [#123](https://github.com/Steven01231/SOEN345-Winter2026/issues/123) |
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
<img width="1666" height="871" alt="Screenshot 2026-04-13 at 5 23 06 PM" src="https://github.com/user-attachments/assets/e7a89fea-e1c7-48c0-ada7-5814822fe634" />



