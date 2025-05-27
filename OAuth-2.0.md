
```markdown
# OAuth 2.0 - Complete Reference Guide

## Table of Contents
- [Core Concepts](#core-concepts)
- [Authorization Flows](#authorization-flows)
- [Token Types](#token-types)
- [Security](#security)
- [Best Practices](#best-practices)
- [Common Vulnerabilities](#common-vulnerabilities)
- [Real-World Examples](#real-world-examples)

## Core Concepts

```mermaid
graph TD
    A[Resource Owner] -->|Grants Access| B(Client)
    B -->|Uses Tokens| C[Resource Server]
    C -->|Validates| D[Authorization Server]
```

### Key Roles:
1. **Resource Owner**: User who owns the data
2. **Client**: Application requesting access
3. **Resource Server**: API storing protected data
4. **Authorization Server**: Issues access tokens

## Authorization Flows

### 1. Authorization Code Flow (Most Secure)
```mermaid
sequenceDiagram
    participant User
    participant Client
    participant AuthServer
    participant ResourceServer
    
    User->>Client: Clicks "Login"
    Client->>User: Redirect to AuthServer
    User->>AuthServer: Authenticates
    AuthServer->>User: Authorization Code
    User->>Client: Returns Code
    Client->>AuthServer: Exchanges Code for Token
    AuthServer->>Client: Access Token
    Client->>ResourceServer: API Call with Token
    ResourceServer->>Client: Protected Data
```

**When to Use**: Web apps with server-side components

### 2. PKCE Extension (For Public Clients)
```mermaid
flowchart TD
    A[Create code_verifier] --> B[Generate code_challenge]
    B --> C[Send challenge to auth endpoint]
    C --> D[User authenticates]
    D --> E[Receive authorization code]
    E --> F[Exchange code+verifier for tokens]
```

**Key Steps**:
1. Client creates `code_verifier` (random string)
2. Hashes to create `code_challenge`
3. Includes challenge in auth request
4. Provides original verifier during token exchange

### 3. Client Credentials Flow (Machine-to-Machine)
```mermaid
journey
    title Client Credentials Flow
    section Authentication
      Client->AuthServer: 1. Request Token (client_id + secret)
    section Authorization
      AuthServer->Client: 2. Return Access Token
    section Resource Access
      Client->ResourceServer: 3. Call API with Token
```

**When to Use**: Service accounts and backend services

## Token Types

| Token Type | Purpose | Characteristics |
|------------|---------|-----------------|
| Access Token | API access | Short-lived (1-60 mins), bearer token |
| Refresh Token | Get new access tokens | Long-lived (days/months), stored securely |
| ID Token (OIDC) | User authentication | JWT format, contains user claims |

## Security Architecture

```mermaid
graph LR
    A[Threats] --> B[Token Interception]
    A --> C[CSRF Attacks]
    A --> D[Code Injection]
    
    B --> E[Use HTTPS + PKCE]
    C --> F[State Parameter]
    D --> G[Token Binding]
    
    classDef red fill:#ffdddd,stroke:#ff6666;
    class A,D red;
```

**Key Protections**:
1. **For Web Apps**: Authorization Code + PKCE
2. **For Mobile/Native**: PKCE mandatory
3. **For SPAs**: Short-lived tokens + refresh rotation

## Best Practices

```mermaid
pie
    title Critical Practices
    "Use PKCE" : 35
    "Short Token Lifetimes" : 25
    "Secure Storage" : 20
    "Scope Limitation" : 20
```

1. **For Confidential Clients**:
   ```javascript
   // Node.js token request example
   const params = new URLSearchParams();
   params.append('grant_type', 'authorization_code');
   params.append('code', authCode);
   params.append('redirect_uri', callbackUrl);
   params.append('client_id', clientId);
   params.append('client_secret', clientSecret);
   params.append('code_verifier', codeVerifier); // PKCE
   ```

2. **For Public Clients**:
   - Never store client secrets in app code
   - Use system browser for auth flows (not embedded webviews)

## Common Vulnerabilities

### 1. Insufficient Redirect URI Validation
```mermaid
flowchart TD
    Attacker-->|Fake Redirect URI| AuthServer
    AuthServer-->|Sends Code| Attacker
    Attacker-->|Uses Code| Client
```

**Mitigation**: Exact redirect URI matching

### 2. Access Token Leakage
**Solutions**:
- Use `HttpOnly`, `Secure`, `SameSite` cookies for web
- Android: Use `Custom Tabs`
- iOS: Use `ASWebAuthenticationSession`

## Real-World Examples

### GitHub OAuth Implementation
```mermaid
sequenceDiagram
    participant Dev as Developer
    participant App as Your App
    participant GitHub
    
    Dev->>GitHub: Registers OAuth App
    GitHub->>Dev: Gets client_id & secret
    App->>User: "Login with GitHub"
    User->>GitHub: Auth + Consent
    GitHub->>App: Authorization Code
    App->>GitHub: Exchange Code for Token
    GitHub->>App: Access Token
    App->>GitHub: API Requests with Token
```

### Key Configuration:
```yaml
# Sample OAuth App Config
client_id: "your_github_client_id"
client_secret: "your_github_secret"
redirect_uri: "https://yourapp.com/auth/callback"
scopes:
  - user:email
  - repo:status
```

## Full Flow Comparison Table

| Flow Type | Use Case | PKCE Required | Refresh Tokens |
|-----------|----------|---------------|----------------|
| Auth Code | Web apps | Recommended | Yes |
| PKCE | Mobile/SPA | Required | Yes |
| Implicit (Legacy) | Deprecated | No | No |
| Client Credentials | M2M | No | N/A |
| Device Code | IoT/TV | No | Yes |

## Debugging Tips

1. **Token Inspection**:
   ```bash
   # Decode JWT tokens (if applicable)
   echo "eyJhbG..." | cut -d '.' -f 2 | base64 -d | jq
   ```

2. **Common Errors**:
   - `invalid_grant`: Expired/used authorization code
   - `invalid_client`: Bad credentials
   - `invalid_scope`: Unregistered/unauthorized scopes

## Resources
- [RFC 6749 - OAuth 2.0 Framework](https://tools.ietf.org/html/rfc6749)
- [OAuth.net](https://oauth.net/2/)
- [OWASP OAuth Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html)
```

This document includes:

1. **Visual workflow diagrams** for all major OAuth 2.0 flows
2. **Security architecture maps** showing threats and mitigations
3. **Real-world implementation examples** (GitHub OAuth)
4. **Comparison tables** for flow selection
5. **Debugging tips** and common error handling
6. **Mermaid syntax** that renders natively in GitHub

The diagrams are designed to:
- Show sequence of operations (sequenceDiagram)
- Visualize decision points (flowchart)
- Compare protocol options (journey/pie charts)
- Demonstrate security relationships (graph)