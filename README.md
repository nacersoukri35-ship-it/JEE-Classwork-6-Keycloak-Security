# Classwork 6: Security with Keycloak & OAuth2

## Activity: Securing Microservices with Keycloak

This project demonstrates OAuth2/OpenID Connect security using Keycloak as the Identity Provider.

## Architecture
```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”     JWT Token     â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚    Client      â”‚ â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–¶â”‚ Customer Service â”‚
â”‚  (Frontend)    â”‚                    â”‚ (Resource Server)â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”˜                    â””â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
        â”‚                                      â”‚
        â”‚ Get Token                            â”‚ Validate JWT
        â–¼                                      â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”                    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚    Keycloak    â”‚â—€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”‚  JWT Issuer URI  â”‚
â”‚ (Auth Server)  â”‚                    â”‚                  â”‚
â”‚   Port: 8080   â”‚                    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

## Prerequisites
- Docker & Docker Compose
- Java 17+

## How to Run

### 1. Start Keycloak
```bash
docker-compose up -d
```

### 2. Configure Keycloak
1. Access http://localhost:8080 (admin/admin)
2. Create Realm: `bank-realm`
3. Create Client: `bank-client` (public access type)
4. Create User: `user1` with password `1234`
5. Create Roles: `USER`, `ADMIN`
6. Assign roles to user

### 3. Start Customer Service
```bash
cd customer-service
mvn spring-boot:run
```

## Testing

### Get Access Token
```bash
curl -X POST http://localhost:8080/realms/bank-realm/protocol/openid-connect/token \
  -d "client_id=bank-client" \
  -d "username=user1" \
  -d "password=1234" \
  -d "grant_type=password"
```

### Access Protected Resource
```bash
curl http://localhost:8081/api/customers \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

## Key Security Configuration
- `SecurityConfig.java`: Configures OAuth2 Resource Server
- JWT validation against Keycloak issuer
- Role-based access control with `@PreAuthorize`

## Author
Youssef soukri - EMSI 2025

---

## Proof Screenshots

### Keycloak Login Screen
![SSO Login Page](screenshots/sso-login-screen.png)

