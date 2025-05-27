
```markdown
# JSON Web Tokens (JWT) - Complete Reference

## Table of Contents
- [What is JWT?](#what-is-jwt)
- [JWT Structure](#jwt-structure)
- [JWT Claims](#jwt-claims)
- [JWT Signing Algorithms](#jwt-signing-algorithms)
- [JWT Verification Process](#jwt-verification-process)
- [Security Considerations](#security-considerations)
- [Best Practices](#best-practices)
- [Common Vulnerabilities](#common-vulnerabilities)

## What is JWT?
JSON Web Token (JWT) is an open standard (RFC 7519) for securely transmitting information between parties as a JSON object. JWTs are digitally signed and can be verified and trusted.

## JWT Structure
A JWT consists of three parts separated by dots:
```
Header.Payload.Signature
```

### Header
Contains token type and signing algorithm:
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### Payload
Contains claims about the entity:
```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
```

### Signature
Created using:
```
HMACSHA256(
  base64UrlEncode(header) + "." + 
  base64UrlEncode(payload),
  secret
)
```

## JWT Claims

### Standard Claims
| Claim | Description | Example |
|-------|-------------|---------|
| `iss` | Issuer | `"iss": "auth.example.com"` |
| `sub` | Subject | `"sub": "user123"` |
| `aud` | Audience | `"aud": "api.example.com"` |
| `exp` | Expiration Time | `"exp": 1672531200` |
| `nbf` | Not Before | `"nbf": 1672527600` |
| `iat` | Issued At | `"iat": 1672524000` |
| `jti` | JWT ID | `"jti": "abc123xyz456"` |

### Common Custom Claims
| Claim | Description | Example |
|-------|-------------|---------|
| `scope` | OAuth 2.0 permissions | `"scope": "read write"` |
| `roles` | User roles | `"roles": ["admin"]` |
| `email` | User email | `"email": "user@example.com"` |

## JWT Signing Algorithms

### Symmetric (HMAC)
- Uses single secret key
- Algorithms: HS256, HS384, HS512
- Fast but requires secure key distribution

### Asymmetric (RSA/ECDSA)
- Uses public/private key pair
- Algorithms: RS256, ES256, etc.
- More secure for distributed systems

## JWT Verification Process

1. **Extract token** from Authorization header
2. **Split into parts** (header, payload, signature)
3. **Decode header** to get algorithm
4. **Verify signature** using appropriate key
5. **Validate claims**:
   - Check `exp` (expiration)
   - Verify `aud` (audience)
   - Confirm `iss` (issuer)
6. **Check custom claims** (roles, permissions)

## Security Considerations

1. **Always validate signature** before trusting token
2. **Use strong algorithms** (prefer RS256 over HS256)
3. **Set short expiration** (typically 1 hour or less)
4. **Validate all claims** especially `aud` and `iss`
5. **Protect secret keys** - never expose in client code
6. **Use HTTPS** for all token transmissions

## Best Practices

1. **Token Generation**:
   ```javascript
   const token = jwt.sign({
     sub: "user123",
     iss: "your-app",
     exp: Math.floor(Date.now()/1000) + 3600 // 1 hour
   }, secretKey, { algorithm: 'RS256' });
   ```

2. **Token Verification**:
   ```javascript
   jwt.verify(token, publicKey, {
     algorithms: ['RS256'],
     issuer: 'your-app',
     audience: 'api.yourdomain.com'
   });
   ```

3. **Storage**:
   - Web: Use HttpOnly, Secure cookies
   - Mobile: Use secure storage (Keychain/Keystore)

## Common Vulnerabilities

1. **Algorithm Switching**:
   - Attacker changes `alg` to "none"
   - **Fix**: Explicitly specify allowed algorithms

2. **Weak HMAC Keys**:
   - Brute-force attacks possible
   - **Fix**: Use strong, rotated keys

3. **Token Leakage**:
   - Through logs or browser history
   - **Fix**: Never log full tokens

4. **Replay Attacks**:
   - Reusing old tokens
   - **Fix**: Short expiration + `jti` tracking

## Example Implementation

### Node.js JWT Creation
```javascript
const jwt = require('jsonwebtoken');
const payload = {
  sub: "user123",
  name: "John Doe",
  iat: Math.floor(Date.now()/1000),
  exp: Math.floor(Date.now()/1000) + 3600 // 1 hour
};
const token = jwt.sign(payload, privateKey, { algorithm: 'RS256' });
```

### Node.js JWT Verification
```javascript
try {
  const decoded = jwt.verify(token, publicKey, {
    algorithms: ['RS256'],
    issuer: 'your-app',
    maxAge: '1h'
  });
} catch (err) {
  // Handle invalid token
}
```

## Resources
- [RFC 7519 - JWT Specification](https://tools.ietf.org/html/rfc7519)
- [jwt.io Debugger](https://jwt.io)
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html)
```

This markdown document provides a comprehensive reference for JWT implementation that you can directly add to your GitHub wiki. It covers all essential aspects including structure, claims, security considerations, and practical examples.