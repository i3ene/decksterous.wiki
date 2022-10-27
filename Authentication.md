# How do we use Authentication?
To identify user we generate a "JSON Web Token (JWT)" on login and add this to every request HEAD with `x-access-token`.

## Frontend
Login request body payload:
```json
{
   "name": "MyName"
   "password": "MyPassword"
}
```
Login sequence:
```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Database
    Client->>+API: Login Request
    API->>+Database: Get User
    Database-->>-API: User Result
    API->>API: Check Password
    API-->>-Client: Send JWT
    Client->>Client: Store Token
```

## Backend
Any backend process with autentication needed:
```mermaid
sequenceDiagram
    participant Client
    participant API
    Client->>+API: Any Request
    API->>API: Verify Token
    API->>API: Retrieve User Information
    API->>API: Process Request
    API-->>-Client: Any Response
```