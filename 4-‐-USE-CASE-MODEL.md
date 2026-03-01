# Use Case Model

## Use Case Diagram

<img width="602" height="568" alt="User_345" src="https://github.com/user-attachments/assets/8b82016c-e0f0-461b-8196-a46a051627a4" />

<img width="593" height="575" alt="Admin_345" src="https://github.com/user-attachments/assets/530d8ef6-3c7f-46d2-a7c7-28f0a2f7c267" />

## Fully dressed use case scenarios (for main features)

<html>
<body>
<!--StartFragment--><html><head></head><body>
Field | UC-01: Subscription & User Access | UC-02: Event Search & Discovery | UC-03: Event & Reservation Management
-- | -- | -- | --
ID | 01 | 02 | 03
Title | Subscription and User Access | Event Search and Filtering | Event & Booking Management
Description | Allows users to register and log in to the Ticket Reservation System. Includes mandatory credential authentication. | Allows users to find events. Includes mandatory category filtering to organize results. | Allows Customers to Book/Cancel (Optional) and Admins to CRUD events (Mandatory).
Primary Actor | Visitor, Registered Customer, Admin | Customer, Admin | Customer, Admin
Preconditions | User has no session; is on the landing page. | User is on the Search Dashboard. | Customer: Has found an event.Admin: Is authenticated in the backend.
Postconditions | User is authenticated and granted role-based access. | Relevant events are filtered and displayed. | Customer: Ticket reserved/released.Admin: Cloud DB updated.
Inputs | Registration details (email, password), login credentials. | Search keywords, category selection (e.g., Music, Sports). | Customer: Selection of Book/Cancel.Admin: New event details or edit data.
Outputs | Confirmation email; redirect to dashboard; error messages. | Filtered list of events; "No results" message. | Updated reservation status; Updated inventory count.
Main Success Scenario | 1. User opens the portal.2. User selects Sign Up/Login.3. User provides credentials.4. System performs Authentication.5. System redirects to role-based dashboard. | 1. User enters the Search page.2. User inputs keywords.3. System triggers Category Filter.4. System displays matching events.5. User views event details. | 1. Actor accesses Management module.2. Customer: Optionally selects Book or Cancel.3. Admin: Performs Add, Update, or Delete.4. System validates the request and updates Cloud DB.

</body></html><!--EndFragment-->
</body>
</html>