# Architetural Design

## Chosen Software Architecture

### Monolithic Architecture with an internal MVC Structure

The team decided to choose this architecture design as it best describes the structure of our project. The system comprises and is built in one project, where all implementations such as backend, frontend, and database integrations, are done in a single application. However, in order to organize the code, we will separate each component in a MVC structure. This means that we would have 3 different packages that handle different component of the application.

- Model: Responsible for all integrations and manipulations of the database
- View: Responsible for displaying users' demands and givinga  basic layout of the application
- Controller: Responsible for handling all requests from the users, fetching all required data, and responding by displaying the requested data

<img width="1536" height="1024" alt="AD" src="https://github.com/user-attachments/assets/89a47bdf-88a3-43e6-b188-8f4ad9cc5a13" />

