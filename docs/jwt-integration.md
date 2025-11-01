# JWT Integration Guide

**Status**: Draft for Review
**Version**: 0.2.0 (Target)
**Date**: 2025-11-01

---

## Overview

Flarelette v0.2.0 integrates with the `flarelette-jwt` package to provide JWT authentication for Cloudflare Workers. This document describes the integration architecture, configuration, and usage patterns.

**Separation of Concerns:**

- **flarelette-jwt**: JWT creation, verification, JWKS resolution (crypto operations)
- **flarelette**: Middleware, routing, request handling (web framework)

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Flarelette Service                     │
│                                                            │
│  ┌──────────────────────────────────────────────────┐    │
│  │  JWTMiddleware (flarelette.auth)                 │    │
│  │                                                    │    │
│  │  1. Extract Bearer token from Authorization      │    │
│  │  2. Call jwt_kit.verify(token)                   │    │
│  │  3. Store claims in request._jwt_payload         │    │
│  │  4. Return 401 if verification fails             │    │
│  └──────────────────────┬───────────────────────────┘    │
│                          │                                 │
│                          │ delegates to                    │
│                          ▼                                 │
│  ┌──────────────────────────────────────────────────┐    │
│  │  JWTKit (flarelette-jwt package)                 │    │
│  │                                                    │    │
│  │  • Algorithm detection (EdDSA/HS512)             │    │
│  │  • Token verification                             │    │
│  │  • JWKS resolution (via service bindings)        │    │
│  │  • Claim validation (iss, aud, exp)              │    │
│  │  • Thumbprint pinning (optional)                 │    │
│  └──────────────────────┬───────────────────────────┘    │
│                          │                                 │
│                          │ fetches keys from               │
│                          ▼                                 │
│  ┌──────────────────────────────────────────────────┐    │
│  │  Service Binding → Gateway Worker                │    │
│  │  GET /.well-known/jwks.json                      │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

---

## Integration Points

### 1. Dependency

**pyproject.toml:**

```toml
[project]
dependencies = [
    "python-json-logger>=2.0.0",
    "flarelette-jwt>=0.1.0",
]
```

**Install:**

```bash
pip install flarelette
# Automatically installs flarelette-jwt as dependency
```

### 2. Environment Configuration

Flarelette reads the same environment variables as `flarelette-jwt`, with no additional configuration needed.

**Service Configuration (Token Consumer - uses flarelette_jwt.env.profile()):**

```bash
# EdDSA with JWKS (preferred) - AlgType="EdDSA"
JWT_JWKS_SERVICE_NAME=GATEWAY_BINDING
JWT_ISS=https://gateway.internal
JWT_AUD=bond-math.api
JWT_LEEWAY_SECONDS=90

# OR EdDSA with inline public key - AlgType="EdDSA"
JWT_PUBLIC_JWK_NAME=GATEWAY_PUBLIC_KEY
JWT_ISS=https://gateway.internal
JWT_AUD=bond-math.api

# OR HS512 (fallback) - AlgType="HS512"
JWT_SECRET_NAME=INTERNAL_JWT_SECRET
JWT_ISS=https://gateway.internal
JWT_AUD=bond-math.api
```

**Cloudflare Workers Configuration (wrangler.toml):**

```toml
# Service binding for JWKS resolution
[[services]]
binding = "GATEWAY_BINDING"
service = "jwt-gateway"
environment = "production"

[vars]
JWT_JWKS_SERVICE_NAME = "GATEWAY_BINDING"
JWT_ISS = "https://gateway.internal"
JWT_AUD = "bond-math.api"
JWT_LEEWAY_SECONDS = "90"
```

### 3. JWTKit Initialization

**Auto-Configuration (Recommended):**

```python
from flarelette import create_worker_app

# JWTKit is automatically configured from environment
app, logger, on_fetch = create_worker_app("bond-valuation", "2025.11")

# JWT middleware is automatically added if JWT_* env vars present
```

**Manual Configuration:**

```python
from flarelette import App
from flarelette.auth import JWTMiddleware
from flarelette_jwt import JWTKit

# Create JWTKit from environment variables
jwt_kit = JWTKit.from_env()

# Add JWT middleware
app = App()
app.use(JWTMiddleware(jwt_kit, audience="bond-math.api"))
```

**Custom Configuration:**

```python
from flarelette_jwt import JWTKit, JWTConfig

# Explicit configuration (not recommended; use environment variables)
config = JWTConfig(
    algorithm="EdDSA",
    issuer="https://gateway.internal",
    audience="bond-math.api",
    leeway_seconds=90,
    public_jwk_name="GATEWAY_PUBLIC_KEY",
)

jwt_kit = JWTKit(config)
app.use(JWTMiddleware(jwt_kit, audience="bond-math.api"))
```

### 4. Token Verification Flow

```python
# Step 1: Middleware extracts token from Authorization header
# Authorization: Bearer eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9...

# Step 2: Middleware calls jwt_kit.verify(token)
payload = await jwt_kit.verify(
    token,
    issuer="https://gateway.internal",
    audience="bond-math.api",
)

# Step 3: If successful, payload returned (None if failed)
if payload is None:
    return Response("Unauthorized", status=401)

# Step 4: Middleware stores claims in request
request._jwt_payload = payload

# Step 5: Handler accesses claims via get_actor()
actor = get_actor(request)
```

---

## Token Structure

### Internal JWT (Gateway-Minted)

Flarelette services expect internal JWTs conforming to `JwtPayload` from `flarelette_jwt.env`:

```json
{
  "iss": "https://gateway.internal",
  "aud": "bond-math.api",
  "sub": "user:12345",
  "scope": "read:public valuation:write",
  "scopes": ["read:public", "valuation:write"],
  "roles": ["analyst"],
  "cid": "req-9b2...",
  "iat": 1730440000,
  "exp": 1730440900,
  "act": {
    "sub": "auth0|123",
    "act": {
      "iss": "https://tenant.auth0.com/",
      "sub": "auth0|123",
      "perms": ["read:public", "valuation:write"],
      "role": "analyst",
      "org": "org123",
      "uid": "user456"
    }
  }
}
```

**Standard Claims (RFC 7519, per JwtPayload):**

- `iss` (Issuer): Gateway URL (`https://gateway.internal`)
- `aud` (Audience): Service or mesh identifier (`bond-math.api`) - `str | list[str]`
- `sub` (Subject): User identifier (`user:12345` or `anon:<nonce>`)
- `exp` (Expiration): Unix timestamp
- `iat` (Issued At): Unix timestamp
- `nbf` (Not Before): Unix timestamp (optional)
- `jti` (JWT ID): Unique identifier (optional)

**OIDC & Custom Claims (per JwtPayload):**

- `scope` (Scope): Space-separated scope string (OAuth2)
- `scopes` (Scopes): Scopes as array
- `roles` (Roles): User roles array
- `permissions` (Permissions): Permission strings (optional)
- `cid` / `client_id`: Client/correlation ID
- `act` (Actor): RFC 8693 ActorClaim (user context)

### Actor Claim (RFC 8693)

The `act` claim preserves user identity through the service chain, following `ActorClaim` from `flarelette_jwt.env`:

```json
{
  "act": {
    "sub": "auth0|123",                      // Service/user identifier
    "act": {                                 // Nested ActorClaim (recursive)
      "iss": "https://tenant.auth0.com/",   // Original issuer
      "sub": "auth0|123",                    // External user ID
      "perms": ["read:reports", "write:data"], // User permissions (custom)
      "role": "analyst",                     // User role (custom)
      "org": "org123",                       // Organization (custom)
      "uid": "user456"                       // Internal user ID (custom)
    }
  }
}
```

**ActorClaim Type (from flarelette_jwt.env):**

```python
from flarelette_jwt.env import ActorClaim, JwtValue

# Base ActorClaim (TypedDict, total=False):
class ActorClaim(TypedDict, total=False):
    sub: str                          # Service/user identifier acting on behalf
    act: dict[str, JwtValue]          # Nested ActorClaim (recursive delegation chain)

# Extended by flarelette with custom fields:
# - iss: str                          # Original issuer (Auth0, etc.)
# - perms: list[str]                  # User permissions/scopes
# - role: str | None                  # User role
# - org: str | None                   # Organization ID
# - uid: str | None                   # Internal user ID

# Automatically extracted by get_actor(request)
```

---

## Configuration Strategies

### Strategy 1: EdDSA with Service Binding (Recommended)

**Best for:** Production, multi-service mesh, key rotation

**Benefits:**

- Asymmetric verification (no shared secrets)
- Service bindings avoid public HTTP endpoints
- JWKS enables key rotation without service restarts
- Better security properties (Ed25519)

**Configuration:**

```bash
JWT_JWKS_SERVICE_NAME=GATEWAY_BINDING
JWT_ISS=https://gateway.internal
JWT_AUD=bond-math.api
JWT_LEEWAY_SECONDS=90
```

**wrangler.toml:**

```toml
[[services]]
binding = "GATEWAY_BINDING"
service = "jwt-gateway"
environment = "production"

[vars]
JWT_JWKS_SERVICE_NAME = "GATEWAY_BINDING"
JWT_ISS = "https://gateway.internal"
JWT_AUD = "bond-math.api"
```

**Gateway Exposes:**

```
GET https://gateway.internal/.well-known/jwks.json

{
  "keys": [
    {
      "kid": "gateway-2025-11",
      "kty": "OKP",
      "crv": "Ed25519",
      "x": "base64url_encoded_public_key"
    }
  ]
}
```

**Caching:**

- 5-minute cooldown between JWKS fetches
- Automatic refresh on key-not-found

**Secret Management (Gateway):**

**Critical:** Private keys should be ephemeral and rotated automatically. Never commit keys to version control.

```bash
# Generate Ed25519 keypair during deployment
openssl genpkey -algorithm ed25519 -outform PEM -out private.pem
openssl pkey -in private.pem -pubout -outform PEM -out public.pem

# Convert to JWK and store as secret (no human ever sees this)
PRIVATE_JWK=$(python3 -c "
import json
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import ed25519

with open('private.pem', 'rb') as f:
    private_key = serialization.load_pem_private_key(f.read(), password=None)

# Export as JWK
print(json.dumps({
    'kty': 'OKP',
    'crv': 'Ed25519',
    'd': base64url_encode(private_key_bytes)
}))
")

wrangler secret put GATEWAY_PRIVATE_KEY <<< "$PRIVATE_JWK"

# Clean up immediately (never store these)
shred -u private.pem public.pem
```

**Automated Rotation (Every 90 Days):**

```python
# Scheduled rotation service (runs on Cloudflare Durable Objects or external service)
async def rotate_gateway_keypair():
    # 1. Generate new Ed25519 keypair
    private_key = ed25519.Ed25519PrivateKey.generate()
    public_key = private_key.public_key()

    # 2. Create new kid
    kid = f"gateway-{datetime.now().strftime('%Y-%m')}"

    # 3. Add to JWKS (both old and new keys present)
    await add_key_to_jwks(public_key, kid)

    # 4. Update gateway to sign with new kid
    await update_gateway_signing_key(private_key, kid)

    # 5. Wait for max TTL + cache expiry (15m + 5m = 20m)
    await asyncio.sleep(1200)

    # 6. Remove old key from JWKS
    await remove_old_key_from_jwks()
```

### Strategy 2: EdDSA with Inline Public Key

**Best for:** Simple deployments, single gateway, no rotation

**Benefits:**

- Asymmetric verification
- No JWKS fetching overhead
- Simpler configuration

**Limitations:**

- Key rotation requires service redeployment
- No automatic key discovery

**Configuration:**

```bash
JWT_PUBLIC_JWK_NAME=GATEWAY_PUBLIC_KEY
JWT_ISS=https://gateway.internal
JWT_AUD=bond-math.api
```

**wrangler.toml:**

```toml
[vars]
JWT_PUBLIC_JWK_NAME = "GATEWAY_PUBLIC_KEY"
JWT_ISS = "https://gateway.internal"
JWT_AUD = "bond-math.api"
```

**Secret (wrangler secret put):**

```bash
# Gateway's Ed25519 public key (JWK format)
echo '{"kty":"OKP","crv":"Ed25519","x":"..."}' | wrangler secret put GATEWAY_PUBLIC_KEY
```

**Secret Management:**

**Gateway (Private Key):**

```bash
# Generate during deployment, never commit
PRIVATE_KEY=$(openssl genpkey -algorithm ed25519 -outform PEM)
wrangler secret put GATEWAY_PRIVATE_KEY --env production <<< "$PRIVATE_KEY"
```

**Service (Public Key):**

```bash
# Extract public key from gateway's private key
PUBLIC_KEY=$(echo "$PRIVATE_KEY" | openssl pkey -pubout -outform PEM)
wrangler secret put GATEWAY_PUBLIC_KEY --env production <<< "$PUBLIC_KEY"
```

**Rotation:**

- Generate new keypair every 90 days
- Update both gateway (private) and services (public)
- Coordinate deployment (brief downtime acceptable)
- Use Strategy 1 (JWKS) for zero-downtime rotation

### Strategy 3: HS512 with Shared Secret

**Best for:** Development, testing, single-service prototypes

**Benefits:**

- Simple setup (one shared secret)
- Fast verification (<1ms)
- No JWKS fetching

**Limitations:**

- Symmetric key (both sides can mint tokens)
- Secret distribution challenge
- Rotation requires coordination

**Configuration:**

```bash
JWT_SECRET_NAME=INTERNAL_JWT_SECRET
JWT_ISS=https://gateway.internal
JWT_AUD=bond-math.api
```

**wrangler.toml:**

```toml
[vars]
JWT_SECRET_NAME = "INTERNAL_JWT_SECRET"
JWT_ISS = "https://gateway.internal"
JWT_AUD = "bond-math.api"
```

**Secret (wrangler secret put):**

```bash
# 32+ byte base64url-encoded secret
wrangler secret put INTERNAL_JWT_SECRET
```

**Secret Management:**

**Generate Cryptographically Secure Secret:**

```bash
# Generate 48-byte (384-bit) secret during deployment
SECRET=$(openssl rand -base64 48)

# Store in Cloudflare Workers Secrets (no human ever sees this)
echo "$SECRET" | wrangler secret put INTERNAL_JWT_SECRET --env production

# Verify secret strength (must be >= 32 bytes)
echo "$SECRET" | base64 -d | wc -c  # Should output >= 32
```

**Automated Rotation (Zero-Downtime):**

```bash
#!/bin/bash
# Rotate HS512 secret every 90 days

# 1. Generate new secret
NEW_SECRET=$(openssl rand -base64 48)

# 2. Deploy gateway and services with dual-secret support
#    Gateway signs with NEW_SECRET
#    Services verify with both OLD and NEW secrets (grace period)
echo "$NEW_SECRET" | wrangler secret put INTERNAL_JWT_SECRET_NEW --env production

# 3. Update gateway to sign with new secret
# Update JWT_SECRET_NAME=INTERNAL_JWT_SECRET_NEW

# 4. Wait for max TTL (15 minutes)
sleep 900

# 5. Remove old secret
wrangler secret delete INTERNAL_JWT_SECRET --env production

# 6. Rename new → current
echo "$NEW_SECRET" | wrangler secret put INTERNAL_JWT_SECRET --env production
wrangler secret delete INTERNAL_JWT_SECRET_NEW --env production
```

**Security Warning:**

- ⚠️ **Symmetric keys allow both sides to mint tokens** - Gateway AND services can create valid JWTs
- ⚠️ **Secret distribution is a security risk** - Same secret must be shared with all services
- ⚠️ **Prefer EdDSA (Strategy 1 or 2) for production** - Asymmetric keys prevent services from minting tokens

**When to Use HS512:**

- ✅ Development/testing environments
- ✅ Single-service prototypes
- ✅ High-throughput services where EdDSA verification is a bottleneck (<1ms vs ~5ms)
- ❌ Multi-service production mesh (use EdDSA instead)

---

## Usage Patterns

### Pattern 1: Basic JWT Verification

```python
from flarelette import create_worker_app, Request, JsonResponse

app, logger, on_fetch = create_worker_app("my-service", "1.0")

@app.route("/data", methods=["GET"])
async def get_data(request: Request) -> JsonResponse:
    # JWT automatically verified by middleware
    # If we reach here, token is valid

    # Access claims directly
    payload = request._jwt_payload
    user_id = payload.get("sub")

    return JsonResponse({"data": [], "user": user_id})
```

### Pattern 2: Actor-Based Access Control

```python
from flarelette import create_worker_app, Request, JsonResponse
from flarelette.auth import get_actor

app, logger, on_fetch = create_worker_app("my-service", "1.0")

@app.route("/reports", methods=["GET"])
async def list_reports(request: Request) -> JsonResponse:
    actor = get_actor(request)

    # Filter reports by organization
    reports = await fetch_reports(organization=actor.org)

    logger.info("Listed reports", extra={
        "user_id": actor.sub,
        "org": actor.org,
        "count": len(reports),
    })

    return JsonResponse({"reports": reports})
```

### Pattern 3: Scope-Based Authorization

```python
from flarelette import create_worker_app, Request, JsonResponse
from flarelette.auth import require_scopes

app, logger, on_fetch = create_worker_app("bond-valuation", "2025.11")

@app.route("/valuation/run", methods=["POST"])
@require_scopes("valuation:write")
async def run_valuation(request: Request) -> JsonResponse:
    # Only accessible if actor has "valuation:write" scope
    actor = get_actor(request)

    result = await perform_valuation()

    return JsonResponse({"result": result})
```

### Pattern 4: Role-Based Authorization

```python
from flarelette import create_worker_app, Request, JsonResponse
from flarelette.auth import require_roles

app, logger, on_fetch = create_worker_app("admin-service", "1.0")

@app.route("/config", methods=["PUT"])
@require_roles("admin", "superuser")
async def update_config(request: Request) -> JsonResponse:
    # Only accessible if actor.role is "admin" OR "superuser"
    actor = get_actor(request)

    await update_configuration()

    return JsonResponse({"status": "updated"})
```

### Pattern 5: Combined Authorization

```python
from flarelette import create_worker_app, Request, JsonResponse
from flarelette.auth import require_scopes, require_roles

app, logger, on_fetch = create_worker_app("sensitive-service", "1.0")

@app.route("/sensitive-operation", methods=["POST"])
@require_roles("admin")
@require_scopes("sensitive:write", "audit:log")
async def sensitive_operation(request: Request) -> JsonResponse:
    # Requires:
    # - Role: "admin"
    # - Scopes: "sensitive:write" AND "audit:log"

    actor = get_actor(request)

    await perform_sensitive_operation()
    await log_audit_trail(actor)

    return JsonResponse({"status": "completed"})
```

### Pattern 6: Anonymous Endpoints

For public endpoints that don't require authentication, simply don't add the JWT middleware or make it conditional:

```python
from flarelette import App, Request, JsonResponse, create_worker_handler

app = App()

# No JWT middleware for this app

@app.route("/public/health", methods=["GET"])
async def health(request: Request) -> JsonResponse:
    return JsonResponse({"status": "healthy"})

@app.route("/public/news", methods=["GET"])
async def news(request: Request) -> JsonResponse:
    articles = await fetch_public_news()
    return JsonResponse({"articles": articles})

on_fetch = create_worker_handler(app)
```

**Note:** In the gateway pattern, even "public" routes should receive an anonymous internal JWT with `sub="anon:<nonce>"` and minimal scopes like `["read:public"]`.

---

## Error Handling

### Verification Failures

All JWT verification failures return the same response to prevent information leakage:

**Response (401 Unauthorized):**

```json
{
  "error": "unauthorized",
  "message": "Invalid or expired token"
}
```

**Scenarios:**

- Missing `Authorization` header
- Malformed token (not three base64url parts)
- Invalid signature
- Expired token (`exp` claim)
- Wrong issuer (`iss` claim)
- Wrong audience (`aud` claim)
- Missing required claims

**Security Notes:**

- No distinction between "invalid" and "expired"
- No token structure leaked in error messages
- Generic message prevents timing attacks

### Authorization Failures

**Scope Requirement Failure (403 Forbidden):**

```json
{
  "error": "forbidden",
  "message": "Insufficient permissions"
}
```

**Role Requirement Failure (403 Forbidden):**

```json
{
  "error": "forbidden",
  "message": "Insufficient permissions"
}
```

### Configuration Errors

Configuration errors fail fast at startup:

```python
# Missing required environment variable
RuntimeError: JWT configuration incomplete: JWT_ISS is required

# Invalid key format
RuntimeError: Invalid JWK format in JWT_PUBLIC_JWK_NAME

# Secret too short
RuntimeError: JWT secret too short: 16 bytes, need >= 32
```

---

## Testing

### Unit Testing JWT Integration

```python
import pytest
from flarelette import App, Request, JsonResponse
from flarelette.auth import JWTMiddleware
from flarelette_jwt import JWTKit, sign

@pytest.fixture
async def jwt_kit():
    """Create JWTKit for testing."""
    # Configure with test keys
    os.environ["JWT_ISS"] = "https://test.internal"
    os.environ["JWT_AUD"] = "test-service"
    os.environ["JWT_SECRET_NAME"] = "TEST_SECRET"
    os.environ["TEST_SECRET"] = base64url_encode(os.urandom(32))

    return JWTKit.from_env()

@pytest.fixture
def app(jwt_kit):
    """Create test app with JWT middleware."""
    app = App()
    app.use(JWTMiddleware(jwt_kit, audience="test-service"))

    @app.route("/protected", methods=["GET"])
    async def protected(request: Request) -> JsonResponse:
        return JsonResponse({"message": "success"})

    return app

async def test_valid_token(app, jwt_kit):
    """Verify valid token is accepted."""
    token = await sign(
        {"sub": "user123", "scp": ["read"]},
        iss="https://test.internal",
        aud="test-service",
        ttl_seconds=3600,
    )

    request = MockRequest(
        method="GET",
        path="/protected",
        headers={"Authorization": f"Bearer {token}"},
    )

    response = await app.handle_request(request)
    assert response.status == 200

async def test_missing_token(app):
    """Verify missing token is rejected."""
    request = MockRequest(
        method="GET",
        path="/protected",
        headers={},
    )

    response = await app.handle_request(request)
    assert response.status == 401

async def test_expired_token(app, jwt_kit):
    """Verify expired token is rejected."""
    token = await sign(
        {"sub": "user123"},
        ttl_seconds=1,
    )

    await asyncio.sleep(2)

    request = MockRequest(
        method="GET",
        path="/protected",
        headers={"Authorization": f"Bearer {token}"},
    )

    response = await app.handle_request(request)
    assert response.status == 401
```

### Integration Testing with Service Bindings

```python
import pytest
from unittest.mock import AsyncMock, MagicMock

@pytest.fixture
def mock_gateway_binding():
    """Mock Cloudflare service binding."""
    binding = MagicMock()

    # Mock JWKS response
    jwks_response = AsyncMock()
    jwks_response.json = AsyncMock(return_value={
        "keys": [
            {
                "kid": "test-key",
                "kty": "OKP",
                "crv": "Ed25519",
                "x": "base64url_public_key",
            }
        ]
    })

    binding.fetch = AsyncMock(return_value=jwks_response)

    return binding

async def test_jwks_resolution(app, mock_gateway_binding):
    """Verify JWKS resolution via service binding."""
    # Configure environment to use service binding
    os.environ["JWT_JWKS_SERVICE_NAME"] = "GATEWAY_BINDING"

    # Inject mock binding
    jwt_kit = JWTKit.from_env(env={"GATEWAY_BINDING": mock_gateway_binding})

    # Create token signed with corresponding private key
    token = create_eddsa_token()

    request = MockRequest(
        headers={"Authorization": f"Bearer {token}"},
    )

    response = await app.handle_request(request)

    # Verify JWKS was fetched
    mock_gateway_binding.fetch.assert_called_once_with("/.well-known/jwks.json")

    assert response.status == 200
```

---

## Security Considerations

### Token Handling Best Practices

1. **Never log tokens**

   ```python
   # Bad
   logger.info(f"Received token: {token}")

   # Good
   logger.info("Token received", extra={"token_prefix": token[:10]})
   ```

2. **Use EdDSA when possible**

   - Better security properties than HMAC
   - Prevents token minting by services
   - Smaller signature size

3. **Keep TTL short**

   - 5-15 minutes maximum
   - Limits blast radius of compromised tokens
   - Forces frequent gateway interaction

4. **Validate audience**

   - Prevents token reuse across services
   - Gateway should mint service-specific tokens

5. **Use service bindings**
   - Avoids public HTTP endpoints for JWKS
   - Better performance (direct Worker RPC)
   - Integrated with Cloudflare routing

### Key Rotation Strategy

**Dual-Key JWKS Pattern (Zero-Downtime Rotation):**

1. **Generate new keypair**

   ```bash
   # Gateway generates new Ed25519 keypair
   new_kid="gateway-2025-12"
   ```

2. **Add to JWKS (both keys present)**

   ```json
   {
     "keys": [
       {"kid": "gateway-2025-12", "kty": "OKP", ...},  // New
       {"kid": "gateway-2025-11", "kty": "OKP", ...}   // Old
     ]
   }
   ```

3. **Gateway starts signing with new key**

   ```python
   JWT_KID=gateway-2025-12  # Gateway uses new kid
   ```

4. **Wait for max TTL (15 minutes)**

   - All old tokens expire naturally
   - Services fetch updated JWKS (cache expires)

5. **Remove old key from JWKS**
   ```json
   {
     "keys": [
       {"kid": "gateway-2025-12", "kty": "OKP", ...}  // Only new
     ]
   }
   ```

**Rotation Frequency:**

- Regular rotation: Every 90 days
- Emergency rotation: Immediately if compromise suspected

### Threat Model

**Assumptions:**

- Gateway is trusted (mints internal tokens)
- Service bindings are secure (Cloudflare internal routing)
- Secrets are managed securely (Cloudflare Secrets)

**In Scope:**

- Token verification (signature, expiration, audience)
- Scope-based authorization
- Actor claim validation

**Out of Scope:**

- External token validation (gateway responsibility)
- Rate limiting (application layer)
- DDoS protection (Cloudflare infrastructure)

**Mitigations:**

- Short TTL limits token lifetime
- Audience validation prevents cross-service reuse
- JWKS caching limits thundering herd
- Fail-silent verification prevents information leakage

---

## Troubleshooting

### Common Issues

**Issue: "Invalid or expired token" errors**

**Possible Causes:**

1. Clock skew between gateway and service
2. Token expired (check TTL)
3. Wrong audience configuration
4. JWKS cache stale (key rotation)

**Solutions:**

1. Increase `JWT_LEEWAY_SECONDS` (default: 90)
2. Check gateway TTL configuration
3. Verify `JWT_AUD` matches gateway-minted audience
4. Wait 5 minutes for JWKS cache to expire

**Issue: "JWT configuration incomplete" error**

**Possible Causes:**

1. Missing environment variables
2. Secret binding not configured in wrangler.toml
3. Wrong secret name

**Solutions:**

1. Check all required env vars are set:
   - `JWT_ISS`
   - `JWT_AUD`
   - `JWT_SECRET_NAME` or `JWT_JWKS_SERVICE_NAME`
2. Verify wrangler.toml has service binding or secret
3. Ensure secret names match exactly

**Issue: JWKS fetch failures**

**Possible Causes:**

1. Service binding not configured
2. Gateway not exposing `/.well-known/jwks.json`
3. Network issues

**Solutions:**

1. Verify service binding in wrangler.toml
2. Test JWKS endpoint manually
3. Check Cloudflare Workers logs

**Issue: "Insufficient permissions" despite correct scopes**

**Possible Causes:**

1. Token has wrong scope structure
2. Gateway not minting correct scopes
3. Case-sensitive scope mismatch

**Solutions:**

1. Log `actor.perms` to verify scopes
2. Check gateway scope mapping logic
3. Ensure exact string matches (case-sensitive)

### Debugging

**Enable Debug Logging:**

```python
import logging
logging.basicConfig(level=logging.DEBUG)

# JWT kit will log verification steps
```

**Inspect Token Claims:**

```python
from flarelette.auth import get_actor

@app.route("/debug", methods=["GET"])
async def debug(request: Request) -> JsonResponse:
    actor = get_actor(request)
    payload = request._jwt_payload

    return JsonResponse({
        "actor": {
            "sub": actor.sub,
            "perms": actor.perms,
            "role": actor.role,
            "org": actor.org,
        },
        "full_payload": payload,
    })
```

**Test Token Verification Manually:**

```python
from flarelette_jwt import JWTKit

jwt_kit = JWTKit.from_env()

token = "eyJhbGciOiJFZERTQSIs..."

payload = await jwt_kit.verify(
    token,
    issuer="https://gateway.internal",
    audience="bond-math.api",
)

if payload is None:
    print("Verification failed")
else:
    print(f"Verified: {payload}")
```

---

## References

### Standards

- [RFC 7519 - JSON Web Token (JWT)](https://tools.ietf.org/html/rfc7519)
- [RFC 8693 - OAuth 2.0 Token Exchange](https://tools.ietf.org/html/rfc8693)
- [RFC 7517 - JSON Web Key (JWK)](https://tools.ietf.org/html/rfc7517)

### External Documentation

- [flarelette-jwt GitHub](https://github.com/chrislyons-dev/flarelette-jwt-kit)
- [flarelette-jwt PyPI](https://pypi.org/project/flarelette-jwt/)
- [Cloudflare Workers Python](https://developers.cloudflare.com/workers/languages/python/)
- [Cloudflare Service Bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/)

### Related Documentation

- [Architecture Documentation](./architecture.md)
- [API Design Documentation](./api-design.md)
- [Implementation Plan](./implementation-plan.md)
