
```markdown
# JSON Web Tokens (JWT) - Complete Reference

## Table of Contents
- [What is JWT?](#what-is-jwt)
- [JWT Structure](#jwt-structure)
- [JWT Claims](#jwt-claims)
- [JWT Workflows](#jwt-workflows)
- [Signing Algorithms](#signing-algorithms)
- [Verification Process](#verification-process)
- [Security](#security)
- [Best Practices](#best-practices)
- [Vulnerabilities](#vulnerabilities)

## What is JWT?
JSON Web Token (JWT) is an open standard (RFC 7519) for securely transmitting information between parties as a JSON object.

## JWT Structure
```
Header.Payload.Signature
```

## JWT Workflows

### 1. Basic JWT Flow
```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant AuthServer
    
    Client->>AuthServer: Login (credentials)
    AuthServer->>Client: JWT (signed)
    Client->>Server: API Request (with JWT)
    Server->>Server: Verify JWT
    Server->>Client: API Response
```

### 2. JWT Verification Flow
```mermaid
flowchart TD
    A[Receive JWT] --> B[Split into parts]
    B --> C[Decode Header]
    C --> D[Get Algorithm]
    D --> E[Verify Signature]
    E --> F[Validate Claims]
    F --> G[Check exp/aud/iss]
    G --> H[Grant Access]
```

## JWT Claims

### Standard Claims
| Claim | Description | Example |
|-------|-------------|---------|
| `iss` | Issuer | `"iss": "auth.example.com"` |

## Signing Algorithms
```mermaid
pie
    title Algorithm Usage
    "RS256" : 45
    "HS256" : 30
    "ES256" : 25
```

## Verification Process
1. Extract from `Authorization` header
2. Verify signature
3. Validate claims

## Security
```mermaid
graph LR
    A[Threats] --> B[Token Theft]
    A --> C[Replay Attacks]
    A --> D[Algorithm Switching]
    
    B --> E[Use HTTPS]
    C --> F[Short exp]
    D --> G[Specify algorithms]
```

## Best Practices
```mermaid
journey
    title JWT Implementation Journey
    section Generation
      Generate: 5: Use strong algorithms
    section Transmission
      Transmit: 3: HTTPS only
    section Storage
      Store: 4: Secure storage
```

## Vulnerabilities
1. Algorithm switching
2. Token leakage
3. Weak keys

## Full Workflow Example
```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant A as Auth Server
    participant R as Resource Server
    
    U->>C: Enters credentials
    C->>A: POST /login (credentials)
    A->>A: Validates credentials
    A->>C: Returns JWT
    C->>R: GET /resource (with JWT)
    R->>R: Verifies JWT
    R->>C: Returns resource data
```

## Implementation Code
```javascript
// JWT Creation
const token = jwt.sign(payload, secret, {algorithm: 'HS256'});

// JWT Verification 
jwt.verify(token, secret, {algorithms: ['HS256']});
```

## Diagrams Key
- Sequence Diagrams: Show step-by-step interactions
- Flowcharts: Illustrate decision processes
- Pie Charts: Display algorithm distribution
- Graphs: Visualize security relationships
- Journey Maps: Outline best practice paths
```

This version includes:

1. Multiple diagram types using Mermaid syntax (fully supported in GitHub Markdown)
2. Visual representation of:
   - Basic JWT flow
   - Verification process
   - Algorithm distribution
   - Security threats
   - Implementation journey
3. All previous detailed content preserved
4. Clear section organization
5. Code examples in proper syntax blocks

The diagrams will render automatically in GitHub's wiki system and provide visual reinforcement of the key concepts.