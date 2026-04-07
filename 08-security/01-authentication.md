# Authentication

## What Is Authentication?

Authentication is the process of **verifying who a user is**. It answers "Are you who you claim to be?"

Note: Authentication ≠ Authorization
- **Authentication**: Who are you? (Identity)
- **Authorization**: What are you allowed to do? (Permissions)

---

## Session-Based Authentication

The server maintains session state. After login, the server creates a session and gives the client a session ID (stored in a cookie).

```
Login:
  Client → POST /login {username, password}
  Server → validates credentials
  Server → creates session in DB/Redis: {session_id: "abc123", user_id: 456}
  Server → sets cookie: Set-Cookie: session_id=abc123; HttpOnly; Secure
  Client → stores cookie

Subsequent requests:
  Client → GET /profile (Cookie: session_id=abc123)
  Server → looks up session_id in Redis → finds user_id=456
  Server → returns profile for user 456
```

### Session Storage Options
```
Memory (in-process): Fast, but doesn't scale horizontally
Redis:               Shared across all instances, fast, can expire
Database:            Durable but slower
```

### Session Security
- `HttpOnly`: Cookie not accessible by JavaScript (prevents XSS theft)
- `Secure`: Cookie only sent over HTTPS
- `SameSite=Strict`: Prevents CSRF (cookie not sent with cross-site requests)
- Short session TTL: Reduce window of stolen session

### Pros
- Easy to invalidate (delete session from Redis)
- Server has full control

### Cons
- Server-side state (harder to scale)
- Session DB can be a bottleneck

---

## JWT (JSON Web Token) Authentication

The server issues a signed token. The client stores it and sends it with each request. The server validates the signature — no database lookup needed.

### JWT Structure
```
Header.Payload.Signature

Header:  {"alg": "HS256", "typ": "JWT"}  → base64url encoded
Payload: {"sub": "456", "name": "Alice", "role": "admin", "exp": 1704067200}
Signature: HMACSHA256(base64(header) + "." + base64(payload), secret_key)
```

### JWT Flow
```
Login:
  Client → POST /login {username, password}
  Server → validates credentials
  Server → creates JWT: {sub: 456, exp: +1hr}  (signed with secret)
  Server → returns JWT in response body
  Client → stores JWT (localStorage or cookie)

Subsequent requests:
  Client → GET /profile (Authorization: Bearer eyJhbGci...)
  Server → validates JWT signature (no DB lookup!)
  Server → extracts user_id from payload
  Server → returns profile
```

### JWT Validation
```python
import jwt

SECRET_KEY = "your-256-bit-secret"

def create_token(user_id, expiry_hours=1):
    payload = {
        "sub": user_id,
        "iat": time.time(),
        "exp": time.time() + expiry_hours * 3600
    }
    return jwt.encode(payload, SECRET_KEY, algorithm="HS256")

def validate_token(token):
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        return payload["sub"]  # user_id
    except jwt.ExpiredSignatureError:
        raise Exception("Token expired")
    except jwt.InvalidTokenError:
        raise Exception("Invalid token")
```

### Access Token + Refresh Token Pattern
Short-lived access token + long-lived refresh token:

```
Access token:  Expires in 15 minutes (used for API calls)
Refresh token: Expires in 30 days (used only to get new access tokens)

When access token expires:
  Client → POST /refresh (with refresh token)
  Server → validates refresh token
  Server → returns new access token (and optionally new refresh token)
```

**Benefits:**
- Access tokens are stateless (no DB lookup per request)
- Refresh tokens can be revoked (stored in DB)
- Short access token lifetime limits damage from theft

### JWT Pros
- **Stateless**: No session store needed
- **Scalable**: Any server can validate without centralized state
- **Cross-domain**: Works easily across microservices

### JWT Cons
- **Can't easily revoke**: A valid JWT is valid until expiry (use refresh token rotation to mitigate)
- **Larger than session ID**: 200-500 bytes vs 32-byte session ID
- **Secret must be kept secure**: If secret is leaked, all tokens can be forged

---

## OAuth 2.0

An authorization framework that allows third-party apps to access user resources without sharing passwords.

### Authorization Code Flow (Most Secure)
```
User: "Login with Google" on MyApp

1. MyApp → Browser → Google /authorize?client_id=...&redirect_uri=myapp.com/callback&scope=email
2. Google → User: "MyApp wants to access your email. Allow?"
3. User: Allows
4. Google → Browser → myapp.com/callback?code=AUTH_CODE_123
5. MyApp Backend → Google: POST /token {code: AUTH_CODE_123, client_secret: ...}
6. Google → MyApp: {access_token: "TOKEN", refresh_token: "REFRESH"}
7. MyApp → Google: GET /userinfo (Authorization: Bearer TOKEN)
8. Google → MyApp: {email: "alice@gmail.com", name: "Alice"}
9. MyApp creates/finds user, issues its own session token to browser
```

**Why the two-step (code → token)?**
The authorization code goes through the browser (URL redirect), but the access token never does. The token is exchanged server-to-server using the client secret. Prevents token interception in browser history.

### OAuth Terminology
| Term | Meaning |
|------|---------|
| Resource Owner | The user |
| Client | Your application |
| Authorization Server | Google / GitHub / etc. |
| Resource Server | API that holds user data |
| Access Token | Short-lived credential to access APIs |
| Scope | What the client wants access to (email, profile, etc.) |

---

## OpenID Connect (OIDC)

OAuth 2.0 handles **authorization** (access to resources). OIDC adds **authentication** (who you are) on top of OAuth 2.0.

OIDC adds an **ID Token** (JWT) that contains claims about the user's identity.

```json
ID Token (JWT payload):
{
  "iss": "https://accounts.google.com",
  "sub": "1234567890",
  "email": "alice@example.com",
  "name": "Alice Smith",
  "iat": 1516239022,
  "exp": 1516242622
}
```

**"Login with Google/GitHub/Apple"** all use OIDC.

---

## SSO (Single Sign-On)

Users log in once and gain access to multiple systems without re-authenticating.

```
User logs into SSO provider (Okta, Auth0, Active Directory)
  → SSO issues token

User accesses App A → App A validates token with SSO → Access granted ✅
User accesses App B → App B validates token with SSO → Access granted ✅
User accesses App C → App C validates token with SSO → Access granted ✅

No separate login for each app!
```

**Protocols:**
- **SAML** (Security Assertion Markup Language): Older, enterprise, XML-based
- **OIDC**: Modern, JSON-based, built on OAuth 2.0

---

## Password Hashing

**NEVER store passwords in plaintext.** Hash them with a slow, salted algorithm.

```python
import bcrypt

# On registration:
def hash_password(password):
    salt = bcrypt.gensalt(rounds=12)  # higher rounds = slower = more secure
    return bcrypt.hashpw(password.encode(), salt)

# On login:
def verify_password(password, stored_hash):
    return bcrypt.checkpw(password.encode(), stored_hash)

# Example:
hashed = hash_password("mypassword123")
# → $2b$12$LQv3c1yqBWVHxkd0LHAkCOYz6TtxMQJqhN8/ByRn6i1V6s1O8y6.

is_valid = verify_password("mypassword123", hashed)  # → True
```

**Why bcrypt (not SHA-256)?**
- SHA-256 is fast — an attacker can test billions of passwords/sec
- Bcrypt is slow by design (configurable "cost factor") — limits brute force
- Modern alternatives: **Argon2** (password hashing competition winner, 2015)

**Salting:** Each password gets a unique random salt before hashing. Prevents rainbow table attacks (precomputed hash tables).

---

## Multi-Factor Authentication (MFA)

Something you know (password) + something you have (phone/token) + something you are (biometric).

**TOTP (Time-based One-Time Password):**
```
User's phone has secret S.
Server also knows S.

At time t:
  OTP = HMAC-SHA1(S, t // 30) % 1,000,000
  → 6-digit code changes every 30 seconds

Google Authenticator, Authy use TOTP.
```

---

## Key Takeaways

1. **Session-based auth** is stateful (requires session store); **JWT** is stateless (no lookup needed)
2. **Access token + refresh token** pattern balances security (short-lived access) with UX (no frequent re-login)
3. **OAuth 2.0** is for authorization (delegated access); **OIDC** adds authentication on top
4. **NEVER store plaintext passwords** — use bcrypt or Argon2 with appropriate cost factor
5. **MFA** dramatically reduces account compromise risk — require for sensitive operations
