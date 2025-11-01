# Flarelette Architecture

**Status**: Draft for Review
**Version**: 0.2.0 (Target)
**Date**: 2025-11-01

---

## Executive Summary

Flarelette is a lightweight, security-first Python microframework for Cloudflare Workers, inspired by Starlette and Hono. This document describes the architecture for v0.2.0, which replaces the embedded JWT implementation with integration of the `flarelette-jwt` package.

**Key Changes from v0.1.2:**

- Replace embedded HMAC-SHA256 JWT with `flarelette-jwt` integration
- Support EdDSA (Ed25519) and HS512 algorithms
- Add JWKS resolution via service bindings
- Implement RFC 8693 token exchange patterns
- Maintain API compatibility where possible
- Clean break from v0.1.2 (no backward compatibility requirement)

---

## Design Principles

### 1. Security First

- JWT authentication is a critical security boundary
- Fail securely (explicit validation, safe defaults)
- Never trust unverified data
- Clear security headers by default
- Constant-time operations for secret comparison

### 2. Minimal & Fast

- Target: <20KB total bundle size (framework + deps)
- Zero heavy dependencies
- Async-native throughout
- Single runtime dependency: `python-json-logger` (~2KB)
- JWT handled by `flarelette-jwt` (separate package)

### 3. Type Safe

- 100% type hint coverage
- `py.typed` marker for distribution
- Protocol-based abstractions
- Mypy strict mode compatible

### 4. Developer Experience

- Flask-style decorator routing (familiar patterns)
- Clear error messages (no cryptic failures)
- Minimal boilerplate via factory functions
- Comprehensive documentation

### 5. Standards Aligned

- RFC 7519 (JWT)
- RFC 8693 (OAuth 2.0 Token Exchange)
- RFC 7807 (Problem Details - future)
- OIDC claims support

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     Cloudflare Workers Runtime                   │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │   on_fetch handler     │
                    │  (service.py factory)  │
                    └────────────────────────┘
                                 │
                                 ▼
                        ┌────────────────┐
                        │   App Core     │
                        │   (app.py)     │
                        └────────────────┘
                                 │
                  ┌──────────────┼──────────────┐
                  ▼              ▼              ▼
          ┌────────────┐  ┌──────────┐  ┌──────────┐
          │ Middleware │  │  Router  │  │ Request/ │
          │   Chain    │  │ (router) │  │ Response │
          └────────────┘  └──────────┘  └──────────┘
                  │
        ┌─────────┼─────────┬──────────┐
        ▼         ▼         ▼          ▼
   ┌────────┐ ┌───────┐ ┌──────┐ ┌────────┐
   │Logging │ │  JWT  │ │ CORS │ │ Custom │
   │        │ │ Auth  │ │      │ │        │
   └────────┘ └───────┘ └──────┘ └────────┘
                  │
                  │ uses
                  ▼
        ┌──────────────────────┐
        │   flarelette-jwt     │
        │  (external package)  │
        │                      │
        │  • Token creation    │
        │  • Verification      │
        │  • JWKS resolution   │
        │  • EdDSA/HS512       │
        └──────────────────────┘
                  │
                  │ calls
                  ▼
        ┌──────────────────────┐
        │  Service Bindings    │
        │  (JWKS, Gateway)     │
        └──────────────────────┘
```

---

## Core Components

### 1. App (`app.py`)

**Responsibilities:**

- Route registration and matching
- Middleware chain orchestration
- Request/response lifecycle management
- Global error handling

**Key Methods:**

```python
class App:
    def route(path: str, methods: list[str]) -> Callable  # Decorator
    def use(middleware: Middleware) -> None               # Add middleware
    async def handle_request(request: Request) -> Response
```

**Design Notes:**

- Middleware executes in registration order (onion model)
- Router matches exact paths first, then patterns (future)
- Errors bubble up to global handler (safe error messages)

### 2. JWT Authentication (`auth.py`)

**Current State (v0.1.2):**

- Embedded HMAC-SHA256 implementation
- Manual base64url encoding/decoding
- Dual-secret rotation support
- ~342 lines of crypto code

**Target State (v0.2.0):**

- Thin wrapper around `flarelette-jwt` package
- Delegates all crypto to external package
- Maintains public API surface
- ~150 lines (60% reduction)

**Responsibilities:**

- Middleware for JWT verification
- Extract and validate claims
- Scope-based authorization decorators
- Actor claim extraction

**Key Classes:**

```python
from flarelette_jwt.env import ActorClaim, JwtPayload

class JWTMiddleware(Middleware):
    """Verify internal JWTs using flarelette-jwt."""
    def __init__(self, jwt_kit: JWTKit, audience: str)
    async def __call__(request: Request, next: NextHandler) -> Response

# ActorClaim from flarelette_jwt.env (TypedDict, total=False):
# {
#     "sub": str,                    # Service/user identifier
#     "act": dict[str, JwtValue]     # Nested ActorClaim (recursive)
# }
#
# Note: flarelette extends ActorClaim with additional fields:
# - iss: Original issuer (Auth0, etc.)
# - perms: User permissions/scopes
# - role: User role (optional)
# - org: Organization ID (optional)
# - uid: Internal user ID (optional)

@dataclass
class InternalJWT:
    """Gateway-minted internal token structure (extends JwtPayload)."""
    iss: str              # Gateway issuer
    sub: str              # Service subject
    aud: str              # Target audience
    exp: int              # Expiration
    rid: str              # Request ID (correlation)
    act: ActorClaim       # Actor (user) context (from flarelette_jwt.env)
```

**Public API:**

```python
from flarelette_jwt.env import ActorClaim

def get_actor(request: Request) -> ActorClaim  # Returns TypedDict from flarelette_jwt.env
def require_scopes(*scopes: str) -> Callable   # Decorator
def require_roles(*roles: str) -> Callable     # Decorator (new)
```

### 3. Request/Response (`request.py`, `response.py`)

**Request Wrapper:**

- Wraps Cloudflare Workers request object
- Provides async JSON parsing
- Header access (case-insensitive)
- URL/query parameter access
- Stores verified JWT claims

**Response Builders:**

- `Response(body, status, headers)`
- `JsonResponse(data, status)`
- Security headers by default:
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY`
  - `X-XSS-Protection: 1; mode=block`

### 4. Router (`router.py`)

**Current:**

- Exact path matching only
- Method filtering (GET, POST, etc.)
- Case-insensitive method names

**Future:**

- Path parameters (`:id` style)
- Wildcard routes (`/api/*`)
- Route groups/prefixes

### 5. Validation (`validation.py`)

**Field-Based Validation:**

```python
@validate_body({
    "settlementDate": Field(type=str, required=True),
    "couponRate": Field(type=float, min_value=0, max_value=1),
    "frequency": Field(type=int, enum=[1, 2, 4, 12]),
})
async def handler(request: Request) -> JsonResponse:
    body = await request.json()  # Already validated
```

**Validation Rules:**

- Type checking (str, int, float, bool, list, dict)
- Required/optional fields
- String length (min_length, max_length)
- Numeric ranges (min_value, max_value)
- Enum values
- Regex patterns
- Custom validators (future)

**Current Gaps:**

- Query parameter validation (placeholder only)
- Path parameter validation (not implemented)

### 6. Service Factory (`service.py`)

**Factory Functions:**

```python
def create_app(
    service_name: str,
    version: str,
    enable_health_check: bool = True,
    enable_auth: bool = True,
    enable_logging: bool = True,
) -> tuple[App, StructuredLogger]

def create_worker_app(
    service_name: str,
    version: str,
) -> tuple[App, StructuredLogger, Callable]

def create_worker_handler(app: App) -> Callable
```

**Auto-Configuration:**

- Registers `/health` endpoint if enabled
- Configures JWT middleware from environment variables
- Configures structured logging
- Returns Cloudflare Workers-compatible handler

---

## JWT Integration Architecture

### Token Flow (RFC 8693 Pattern)

```
External Client
    │
    │ (Bearer <Auth0 token>)
    ▼
┌─────────────────────┐
│   Gateway Worker    │
│                     │
│ 1. Verify external  │
│ 2. Token exchange   │
│ 3. Mint internal    │
└─────────────────────┘
    │
    │ (Bearer <internal JWT>)
    │ Service Binding
    ▼
┌─────────────────────┐
│  Service Worker     │
│  (using flarelette) │
│                     │
│ 1. Verify internal  │
│ 2. Extract actor    │
│ 3. Check scopes     │
│ 4. Business logic   │
└─────────────────────┘
```

### Internal Token Structure

**Claims (follows JwtPayload from flarelette_jwt.env):**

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

**Token Properties:**

- **Algorithm**: AlgType = Literal["HS512", "EdDSA"] (from flarelette_jwt.env)
- **TTL**: 5-15 minutes (default: 15m)
- **Leeway**: 90 seconds (clock skew tolerance)
- **Audience**: Mesh-wide or service-specific (aud: str | list[str])
- **Issuer**: Gateway (`https://gateway.internal`)
- **Actor**: RFC 8693 ActorClaim for user context (from flarelette_jwt.env)

### Configuration Model

**Environment Variables (matches flarelette_jwt.env.profile()):**

**Gateway (Token Producer):**

```bash
# EdDSA Configuration (preferred)
JWT_PRIVATE_JWK_NAME=GATEWAY_PRIVATE_KEY  # Secret binding name
JWT_KID=gateway-key-2025-11               # Key ID
# AlgType auto-detected as "EdDSA"

# OR HS512 Configuration (fallback)
JWT_SECRET_NAME=GATEWAY_JWT_SECRET        # Secret binding name
# AlgType auto-detected as "HS512"

# Common Configuration (see JwtCommonConfig in flarelette_jwt.env)
JWT_ISS=https://gateway.internal          # Issuer
JWT_AUD=bond-math.api                     # Audience (str | list[str])
JWT_TTL_SECONDS=900                       # 15 minutes (ttl_seconds)
JWT_LEEWAY_SECONDS=90                     # Clock skew tolerance (leeway)
```

**Service (Token Consumer):**

```bash
# EdDSA Configuration (preferred)
JWT_JWKS_SERVICE_NAME=GATEWAY_BINDING     # Service binding for JWKS
# OR
JWT_PUBLIC_JWK_NAME=GATEWAY_PUBLIC_KEY    # Public key binding
# OR
JWT_ALLOWED_THUMBPRINTS=abc123,def456     # Key pinning (optional)

# OR HS512 Configuration (fallback)
JWT_SECRET_NAME=INTERNAL_JWT_SECRET       # Secret binding name

# Common Configuration (see JwtCommonConfig in flarelette_jwt.env)
JWT_ISS=https://gateway.internal          # Expected issuer
JWT_AUD=bond-math.api                     # Expected audience
JWT_LEEWAY_SECONDS=90                     # Clock skew tolerance
```

**Configuration Detection (via flarelette_jwt.env.mode()):**

- Algorithm auto-detected from environment variables
- Returns AlgType: Literal["HS512", "EdDSA"]
- Service binding preferred over inline keys
- Inline keys preferred over HTTP JWKS URLs

### JWKS Resolution Strategy

**Priority Order:**

1. **Service Binding** (preferred): `env.GATEWAY_BINDING.fetch('/.well-known/jwks.json')`
2. **Inline Public Key**: `JWT_PUBLIC_JWK` environment variable
3. **HTTP JWKS URL** (future): `JWT_JWKS_URL` with caching

**Caching:**

- 5-minute cooldown between JWKS fetches
- In-memory cache (per Worker instance)
- Automatic refresh on key-not-found

**Security:**

- Thumbprint pinning optional via `JWT_ALLOWED_THUMBPRINTS`
- `kid` header required for JWKS verification
- Key rotation via dual-key JWKS (grace period)

---

## Error Handling Strategy

### Philosophy: Fail Silent for Verification

**Pattern**: Return `None` on verification failure, not exceptions.

**Rationale:**

- Simpler middleware code (no exception handling)
- Consistent with `flarelette-jwt` library
- Natural 401/403 responses in route guards
- Easier testing (check null, not catch)

**Implementation:**

```python
# Verification returns None on failure
async def verify_token(token: str) -> dict | None:
    try:
        return await jwt_kit.verify(token)
    except Exception:
        return None  # All errors collapse to None

# Middleware uses None check
async def jwt_middleware(request: Request, next: NextHandler) -> Response:
    token = extract_bearer_token(request)
    if not token:
        return Response("Unauthorized", status=401)

    payload = await verify_token(token)
    if payload is None:
        return Response("Unauthorized", status=401)

    request._jwt_payload = payload
    return await next(request)
```

### Error Types

**Configuration Errors (Fail Fast):**

- Missing required environment variables → `RuntimeError`
- Invalid key format → `RuntimeError`
- Secret too short → `RuntimeError`

**Verification Errors (Fail Silent):**

- Invalid signature → `None`
- Expired token → `None`
- Wrong audience → `None`
- Missing claims → `None`

**Authorization Errors (HTTP Responses):**

- Missing token → 401 Unauthorized
- Invalid token → 401 Unauthorized
- Valid token, insufficient scopes → 403 Forbidden

### HTTP Error Responses

**Standard Format:**

```json
{
  "error": "unauthorized",
  "message": "Invalid or expired token"
}
```

**Status Codes:**

- `401 Unauthorized`: Missing/invalid authentication
- `403 Forbidden`: Valid authentication, insufficient authorization
- `400 Bad Request`: Validation failure
- `404 Not Found`: Route not found
- `500 Internal Server Error`: Unhandled exception

**Security Notes:**

- Never leak token details in error messages
- Use generic "Invalid or expired token" for all verification failures
- Don't distinguish between "invalid" and "expired" to prevent timing attacks

---

## Middleware Chain Pattern

### Execution Order (Onion Model)

```
Request
  │
  ▼
┌─────────────────────────────────────┐
│ LoggingMiddleware (enter)           │
│   ┌─────────────────────────────┐   │
│   │ JWTMiddleware (enter)       │   │
│   │   ┌─────────────────────┐   │   │
│   │   │ CORSMiddleware      │   │   │
│   │   │   ┌─────────────┐   │   │   │
│   │   │   │   Handler   │   │   │   │
│   │   │   └─────────────┘   │   │   │
│   │   │ CORSMiddleware      │   │   │
│   │   └─────────────────────┘   │   │
│   │ JWTMiddleware (exit)        │   │
│   └─────────────────────────────┘   │
│ LoggingMiddleware (exit)            │
└─────────────────────────────────────┘
  │
  ▼
Response
```

### Registration Example

```python
app = App()

# Executes first (outer)
app.use(LoggingMiddleware(logger))

# Executes second
app.use(JWTMiddleware(jwt_kit, audience="bond-math.api"))

# Executes third (inner)
app.use(CORSMiddleware())

# Handler (innermost)
@app.route("/price", methods=["POST"])
async def calculate_price(request: Request) -> JsonResponse:
    return JsonResponse({"price": 99.948})
```

### Middleware Protocol

```python
class Middleware(Protocol):
    async def __call__(
        self,
        request: Request,
        next: NextHandler,
    ) -> Response:
        """
        Process request before/after handler.

        Args:
            request: Incoming request
            next: Next middleware/handler in chain

        Returns:
            Response from handler or early return
        """
        ...
```

### Best Practices

1. **Register logging first** (outer) to capture all requests
2. **Register auth second** to log authentication failures
3. **Register CORS third** for proper preflight handling
4. **Keep middleware stateless** (use request context)
5. **Short-circuit on errors** (don't call `next`)

---

## Testing Strategy

### Test Organization

```
tests/
├── test_app.py           # Core app, routing, middleware chain
├── test_auth.py          # JWT middleware, authorization decorators
├── test_request.py       # Request wrapper
├── test_response.py      # Response builders, security headers
├── test_router.py        # Route matching, method filtering
├── test_validation.py    # Field validation, decorators
├── test_service.py       # Service factory functions
└── fixtures.py           # Shared fixtures (JWT keys, etc.)
```

### Testing Patterns

**Environment Setup:**

```python
@pytest.fixture
def jwt_config(tmp_path):
    """Configure JWT with EdDSA keys."""
    os.environ["JWT_ISS"] = "https://test.internal"
    os.environ["JWT_AUD"] = "test-service"
    os.environ["JWT_PUBLIC_JWK_NAME"] = "TEST_PUBLIC_KEY"
    # ... set up keys in environment
    yield
    # Cleanup
```

**Token Creation for Tests:**

```python
from flarelette_jwt import sign

async def create_test_token(payload: dict) -> str:
    """Create valid test token."""
    return await sign(payload, ttl_seconds=3600)
```

**Negative Testing:**

```python
async def test_expired_token():
    """Verify expired tokens are rejected."""
    token = await create_test_token({"sub": "user123"}, ttl_seconds=1)
    await asyncio.sleep(2)

    response = await app.handle_request(
        MockRequest(headers={"Authorization": f"Bearer {token}"})
    )

    assert response.status == 401
```

### Coverage Targets

- **Core framework**: 95%+ line coverage
- **Auth module**: 90%+ line coverage (critical path)
- **Validation**: 95%+ coverage (all rules)
- **Integration tests**: Key workflows end-to-end

---

## Production Readiness Checklist

### Must Have (v0.2.0)

- [x] Replace embedded JWT with `flarelette-jwt`
- [x] Support EdDSA and HS512
- [x] JWKS resolution via service bindings
- [x] Fail-silent verification pattern
- [x] Comprehensive test suite (90%+ coverage)
- [ ] Migration guide from v0.1.2
- [ ] Updated examples
- [ ] API documentation

### Should Have (v0.2.x)

- [ ] Query parameter validation implementation
- [ ] Path parameter support (`:id` style)
- [ ] CORS middleware
- [ ] Rate limiting middleware
- [ ] Request context/state management
- [ ] Metrics integration (Cloudflare Workers Analytics)

### Nice to Have (v0.3.0)

- [ ] RFC 7807 Problem Details for errors
- [ ] Request size limits
- [ ] Response compression
- [ ] WebSocket support (if Workers support)
- [ ] OpenAPI/Swagger generation

---

## Performance Considerations

### Bundle Size Budget

- **Core framework**: <15KB
- **python-json-logger**: ~2KB
- **Total (excluding flarelette-jwt)**: <17KB

**Note**: `flarelette-jwt` is separate; users install it independently.

### Runtime Performance

**Optimization Strategies:**

- Async-native (no thread pools)
- Minimal allocations in hot paths
- JWKS caching (5-minute cooldown)
- Route matching: O(n) currently, O(1) with hash table (future)

**Expected Performance:**

- Token verification: <5ms (EdDSA), <1ms (HS512)
- Route matching: <1ms
- Middleware chain: <1ms per middleware
- Total overhead: <10ms

---

## Security Considerations

### Threat Model Assumptions

**In Scope:**

- Gateway-minted internal tokens
- Service-to-service authentication
- Scope-based authorization
- Token expiration and rotation

**Out of Scope:**

- DDoS protection (handled by Cloudflare)
- Rate limiting per user (application layer)
- External token validation (gateway responsibility)

### Security Properties

1. **Never see external tokens**: Services only validate internal JWTs
2. **Short-lived tokens**: 5-15 minute TTL limits blast radius
3. **Audience validation**: Prevents token reuse across services
4. **Constant-time comparison**: HMAC verification uses `hmac.compare_digest`
5. **Secure defaults**: Security headers on all responses
6. **No secret leakage**: Errors never expose token details

### Key Rotation Strategy

**Dual-Key JWKS Pattern:**

```json
{
  "keys": [
    {"kid": "gateway-2025-11", "kty": "OKP", "crv": "Ed25519", ...},
    {"kid": "gateway-2025-10", "kty": "OKP", "crv": "Ed25519", ...}
  ]
}
```

**Rotation Steps:**

1. Generate new keypair, add to JWKS with new `kid`
2. Gateway starts signing with new `kid`
3. Services fetch updated JWKS (cache expires)
4. After max TTL (15 minutes), remove old key from JWKS

**Grace Period**: Old key remains in JWKS for one max TTL cycle.

### Secret Management Best Practices

**Critical Principle**: Secrets should be ephemeral, machine-generated, and never seen by humans.

#### Recommended Approach

**Deployment-Time Secret Generation:**

```bash
# Generate secrets during deployment (CI/CD pipeline)
# Never commit secrets to version control

# Generate HS512 secret (32+ bytes)
SECRET=$(openssl rand -base64 48)
wrangler secret put JWT_SECRET <<< "$SECRET"

# Generate Ed25519 keypair
PRIVATE_KEY=$(openssl genpkey -algorithm ed25519 | openssl pkey -outform PEM)
wrangler secret put JWT_PRIVATE_JWK <<< "$PRIVATE_KEY"
```

**Automated Rotation (Background Process):**

```bash
#!/bin/bash
# Rotate secrets every 90 days via cron/scheduled job

# 1. Generate new secret/keypair
NEW_SECRET=$(openssl rand -base64 48)

# 2. Store as "current" secret
wrangler secret put JWT_SECRET_CURRENT <<< "$NEW_SECRET"

# 3. Wait for grace period (15 minutes = max TTL)
sleep 900

# 4. Promote current → main, clean up old
wrangler secret put JWT_SECRET <<< "$NEW_SECRET"
wrangler secret delete JWT_SECRET_CURRENT
```

#### Integration Patterns

**CI/CD Pipeline (GitHub Actions):**

```yaml
- name: Generate ephemeral secrets
  run: |
    # Generate during deployment
    JWT_SECRET=$(openssl rand -base64 48)
    echo "::add-mask::$JWT_SECRET"
    wrangler secret put JWT_SECRET --env production <<< "$JWT_SECRET"

- name: Deploy service
  run: wrangler deploy --env production
```

**Terraform/IaC:**

```hcl
resource "cloudflare_worker_secret" "jwt_secret" {
  account_id = var.cloudflare_account_id
  name       = "JWT_SECRET"
  text       = random_password.jwt_secret.result
  script_name = "my-service"
}

resource "random_password" "jwt_secret" {
  length  = 64
  special = false
}
```

**Secret Rotation Service (Automated):**

```python
# Background service that rotates secrets automatically
async def rotate_jwt_secret():
    """Rotate JWT secret with zero downtime."""
    # 1. Generate new secret
    new_secret = secrets.token_urlsafe(48)

    # 2. Add to JWKS with new kid
    await add_key_to_jwks(new_secret, kid=f"key-{timestamp}")

    # 3. Wait for cache expiry + max TTL
    await asyncio.sleep(300 + 900)  # 5min cache + 15min TTL

    # 4. Remove old key
    await remove_old_key_from_jwks()

# Run every 90 days
schedule.every(90).days.do(rotate_jwt_secret)
```

#### Security Requirements

**Never:**

- ❌ Store secrets in version control (`.env` files, config files)
- ❌ Log secrets (even partially)
- ❌ Share secrets via email, Slack, etc.
- ❌ Reuse secrets across environments
- ❌ Use weak secrets ("changeme", "secret123")

**Always:**

- ✅ Generate secrets programmatically (cryptographically secure)
- ✅ Store in Cloudflare Workers Secrets (encrypted at rest)
- ✅ Rotate regularly (90 days recommended, 365 days maximum)
- ✅ Use secret-name indirection (`JWT_SECRET_NAME` → secret binding)
- ✅ Implement grace periods for zero-downtime rotation
- ✅ Audit secret access (Cloudflare audit logs)

#### Secret Strength Requirements

**HS512 Secrets:**

- Minimum: 32 bytes (256 bits)
- Recommended: 48 bytes (384 bits)
- Format: Base64url-encoded random bytes
- Generation: `openssl rand -base64 48`

**EdDSA Keypairs:**

- Algorithm: Ed25519 (preferred)
- Key size: 256 bits (fixed)
- Format: JWK (JSON Web Key)
- Generation: `openssl genpkey -algorithm ed25519`

#### Monitoring & Alerting

**Track:**

- Secret age (alert at 80 days if rotation not automated)
- Failed verification attempts (potential compromised secret)
- Secret access patterns (unusual access → audit)

**Alert on:**

- Secret approaching expiration (if manual rotation)
- Spike in 401 errors (potential key mismatch during rotation)
- Secret accessed from unexpected locations

---

## Dependencies

### Runtime Dependencies

```toml
[project]
dependencies = [
    "python-json-logger>=2.0.0",
    "flarelette-jwt>=0.1.0",
]
```

**Total Size**: ~17KB (flarelette) + flarelette-jwt

### Development Dependencies

```toml
[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "pytest-asyncio>=0.21.0",
    "pytest-cov>=4.1.0",
    "black>=23.0.0",
    "ruff>=0.1.0",
    "mypy>=1.7.0",
]
```

---

## Future Enhancements

### Planned (Roadmap)

**v0.2.x**:

- Query parameter validation
- Path parameters (`:id` style)
- CORS middleware
- Request context management

**v0.3.x**:

- Rate limiting middleware
- RFC 7807 Problem Details
- OpenAPI/Swagger generation
- Request size limits

**v0.4.x**:

- Response compression
- WebSocket support (if Workers support)
- Streaming responses

### Under Consideration

- GraphQL integration
- Server-sent events (SSE)
- Automatic retry logic
- Circuit breaker pattern
- Distributed tracing integration

---

## References

### Standards

- [RFC 7519 - JSON Web Token (JWT)](https://tools.ietf.org/html/rfc7519)
- [RFC 8693 - OAuth 2.0 Token Exchange](https://tools.ietf.org/html/rfc8693)
- [RFC 7807 - Problem Details for HTTP APIs](https://tools.ietf.org/html/rfc7807)

### Related Projects

- [Starlette](https://www.starlette.io/) - Python ASGI framework
- [Hono](https://hono.dev/) - TypeScript edge framework
- [flarelette-jwt-kit](https://github.com/chrislyons-dev/flarelette-jwt-kit) - JWT toolkit

### Documentation

- [Cloudflare Workers Python Runtime](https://developers.cloudflare.com/workers/languages/python/)
- [Pyodide](https://pyodide.org/) - Python in WebAssembly
