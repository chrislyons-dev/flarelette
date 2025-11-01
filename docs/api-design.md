# Flarelette API Design

**Status**: Draft for Review
**Version**: 0.2.0 (Target)
**Date**: 2025-11-01

---

## Design Philosophy

### Security First

JWT authentication is a **critical security boundary**. Every API decision prioritizes security over convenience.

### Clear & Explicit

Function signatures make security implications obvious. No hidden behavior, no magic defaults.

### Fail Securely

- Invalid tokens return `None` (fail-silent verification)
- Missing tokens return 401 Unauthorized
- Insufficient permissions return 403 Forbidden

### Standards Aligned

- RFC 7519 (JWT structure and claims)
- RFC 8693 (OAuth 2.0 Token Exchange for actor claims)
- OIDC claims support (`sub`, `iss`, `aud`, `email`, etc.)

---

## Core API

### Application

```python
from flarelette import App

app = App()
```

**Methods:**

#### `app.route(path: str, methods: list[str]) -> Callable`

Decorator for registering route handlers.

```python
@app.route("/health", methods=["GET"])
async def health(request: Request) -> Response:
    return JsonResponse({"status": "healthy"})

@app.route("/calculate", methods=["POST", "PUT"])
async def calculate(request: Request) -> Response:
    return JsonResponse({"result": 42})
```

**Parameters:**

- `path`: Exact URL path (e.g., `/api/users`)
- `methods`: List of HTTP methods (case-insensitive)

**Returns:** Decorator function

**Notes:**

- Routes are matched in registration order
- First match wins
- Path parameters (`:id` style) not yet supported (planned v0.2.x)

#### `app.use(middleware: Middleware) -> None`

Register middleware in the execution chain.

```python
from flarelette import App
from flarelette.auth import JWTMiddleware
from flarelette.logging import LoggingMiddleware

app = App()

# Execution order: outer → inner
app.use(LoggingMiddleware(logger))      # Executes first
app.use(JWTMiddleware(jwt_kit, "api"))  # Executes second
app.use(custom_middleware)               # Executes third
```

**Parameters:**

- `middleware`: Callable matching `Middleware` protocol

**Returns:** None

**Execution Model:** Onion pattern (request flows outer→inner, response flows inner→outer)

#### `async app.handle_request(request: Request) -> Response`

Handle incoming request (internal - called by Workers runtime).

**Parameters:**

- `request`: `Request` object wrapping Cloudflare Workers request

**Returns:** `Response` object

**Notes:**

- Executes middleware chain
- Matches route
- Invokes handler
- Global error handling

---

### Request

```python
from flarelette import Request

# Created by framework, passed to handlers
async def handler(request: Request) -> Response:
    ...
```

**Properties:**

#### `request.method: str`

HTTP method (uppercase, e.g., `"GET"`, `"POST"`).

#### `request.url: str`

Full request URL.

#### `request.path: str`

URL path (e.g., `/api/users`).

#### `request.headers: dict[str, str]`

Request headers (case-insensitive keys).

```python
auth_header = request.headers.get("authorization")
content_type = request.headers.get("Content-Type")
```

**Methods:**

#### `async request.json() -> Any`

Parse request body as JSON.

```python
@app.route("/calculate", methods=["POST"])
@validate_body({"value": Field(type=float, required=True)})
async def calculate(request: Request) -> JsonResponse:
    body = await request.json()  # Already validated
    result = body["value"] * 2
    return JsonResponse({"result": result})
```

**Returns:** Parsed JSON (dict, list, etc.)

**Raises:** `json.JSONDecodeError` if invalid JSON

**Notes:**

- Body is consumed on first call
- Subsequent calls return cached value
- Use `@validate_body` decorator to ensure valid structure

#### `request.query_params: dict[str, str]`

URL query parameters.

```python
# Request: /search?q=bond&limit=10
query = request.query_params.get("q")      # "bond"
limit = request.query_params.get("limit")  # "10" (string)
```

**Returns:** Dict of query string parameters

**Notes:**

- Values are always strings (convert as needed)
- Multiple values with same key: last one wins
- Use `@validate_query` decorator for validation (planned v0.2.x)

---

### Response

```python
from flarelette import Response, JsonResponse

# Text response
return Response("Hello, world!", status=200)

# JSON response (preferred)
return JsonResponse({"message": "Success"}, status=200)

# With custom headers
return JsonResponse(
    {"data": [1, 2, 3]},
    status=200,
    headers={"Cache-Control": "max-age=3600"}
)
```

**Constructor:**

#### `Response(body: str, status: int = 200, headers: dict[str, str] | None = None)`

Create HTTP response with text body.

**Parameters:**

- `body`: Response body (string)
- `status`: HTTP status code (default: 200)
- `headers`: Additional headers (optional)

**Default Security Headers:**

```python
{
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "DENY",
    "X-XSS-Protection": "1; mode=block",
}
```

#### `JsonResponse(data: Any, status: int = 200, headers: dict[str, str] | None = None)`

Create HTTP response with JSON body.

**Parameters:**

- `data`: JSON-serializable data (dict, list, etc.)
- `status`: HTTP status code (default: 200)
- `headers`: Additional headers (optional)

**Automatic Headers:**

- `Content-Type: application/json`
- Security headers (same as `Response`)

**Notes:**

- Uses `json.dumps()` for serialization
- Non-serializable objects raise `TypeError`

---

## Authentication API

### JWT Middleware

```python
from flarelette.auth import JWTMiddleware
from flarelette_jwt import JWTKit

# Configure JWT kit
jwt_kit = JWTKit.from_env()

# Add middleware
app.use(JWTMiddleware(
    jwt_kit=jwt_kit,
    audience="bond-math.api"  # Expected audience
))
```

**Constructor:**

#### `JWTMiddleware(jwt_kit: JWTKit, audience: str)`

Middleware for verifying internal JWTs.

**Parameters:**

- `jwt_kit`: Configured `JWTKit` instance (from `flarelette-jwt` package)
- `audience`: Expected `aud` claim value

**Behavior:**

1. Extract `Bearer` token from `Authorization` header
2. Verify token using `jwt_kit.verify()`
3. If valid: store claims in `request._jwt_payload`, call next handler
4. If invalid/missing: return 401 Unauthorized

**Error Responses:**

- Missing `Authorization` header → 401
- Invalid/malformed token → 401
- Expired token → 401
- Wrong audience → 401
- Signature verification failure → 401

**Security Notes:**

- Error messages are generic: `"Invalid or expired token"`
- No detail leakage (prevents timing attacks)
- Uses constant-time comparison for secrets

---

### Actor Claim Extraction

```python
from flarelette import Request
from flarelette.auth import get_actor, ActorClaim

@app.route("/reports", methods=["GET"])
async def list_reports(request: Request) -> JsonResponse:
    actor = get_actor(request)

    # Actor contains user context from external token
    user_id = actor.sub           # "auth0|123"
    permissions = actor.perms     # ["read:reports", "write:reports"]
    role = actor.role             # "analyst"
    organization = actor.org      # "org123"

    # Query reports for this user/org
    reports = await fetch_reports(organization)
    return JsonResponse({"reports": reports})
```

#### `get_actor(request: Request) -> ActorClaim`

Extract actor claim from verified JWT.

**Parameters:**

- `request`: Request with verified JWT (must have passed through `JWTMiddleware`)

**Returns:** `ActorClaim` dataclass with user context

**Raises:** `RuntimeError` if JWT not present (middleware not configured)

**ActorClaim Structure (from flarelette_jwt.env):**

```python
from flarelette_jwt.env import ActorClaim, JwtValue

# Base ActorClaim (TypedDict, total=False):
# {
#     "sub": str,                    # Service/user identifier
#     "act": dict[str, JwtValue]     # Nested ActorClaim (recursive delegation)
# }

# Extended by flarelette with additional fields:
# {
#     "iss": str,                    # Original issuer (e.g., "https://tenant.auth0.com/")
#     "sub": str,                    # User ID (e.g., "auth0|123")
#     "perms": list[str],            # User permissions (e.g., ["read:data", "write:data"])
#     "role": str | None,            # User role (e.g., "analyst", "admin")
#     "org": str | None,             # Organization ID (e.g., "org123")
#     "uid": str | None              # Internal user ID (e.g., "user456")
# }
```

**RFC 8693 Alignment:**

- Maps to `act` claim in internal JWT
- Represents "who the gateway is acting on behalf of"
- Preserves original user identity through service chain

---

### Authorization Decorators

#### `@require_scopes(*scopes: str)`

Require all specified scopes (permissions) to access route.

```python
from flarelette.auth import require_scopes

@app.route("/valuation/run", methods=["POST"])
@require_scopes("valuation:write")
async def run_valuation(request: Request) -> JsonResponse:
    # Only reached if actor has "valuation:write" scope
    actor = get_actor(request)
    return JsonResponse({"status": "running"})

@app.route("/admin/config", methods=["PUT"])
@require_scopes("admin:read", "admin:write")
async def update_config(request: Request) -> JsonResponse:
    # Requires BOTH scopes
    return JsonResponse({"status": "updated"})
```

**Parameters:**

- `*scopes`: One or more required scope strings

**Behavior:**

1. Extract actor from request
2. Check if `actor.perms` contains all required scopes
3. If yes: call handler
4. If no: return 403 Forbidden

**Error Response:**

```json
{
  "error": "forbidden",
  "message": "Insufficient permissions"
}
```

**Notes:**

- All scopes must be present (AND logic)
- Scope strings are exact matches (case-sensitive)
- Empty scopes list = no restriction (not recommended)

#### `@require_roles(*roles: str)` (NEW in v0.2.0)

Require at least one of the specified roles to access route.

```python
from flarelette.auth import require_roles

@app.route("/reports", methods=["GET"])
@require_roles("analyst", "admin")
async def list_reports(request: Request) -> JsonResponse:
    # Accessible if actor.role is "analyst" OR "admin"
    return JsonResponse({"reports": []})
```

**Parameters:**

- `*roles`: One or more allowed role strings

**Behavior:**

1. Extract actor from request
2. Check if `actor.role` matches any of the specified roles
3. If yes: call handler
4. If no: return 403 Forbidden

**Error Response:**

```json
{
  "error": "forbidden",
  "message": "Insufficient permissions"
}
```

**Notes:**

- Only one role must match (OR logic)
- Role strings are exact matches (case-sensitive)
- If `actor.role` is `None`, always returns 403

---

## Validation API

### Field Validation

```python
from flarelette import Field, validate_body

@app.route("/price", methods=["POST"])
@validate_body({
    "settlementDate": Field(type=str, required=True),
    "couponRate": Field(type=float, min_value=0, max_value=1),
    "frequency": Field(type=int, enum=[1, 2, 4, 12]),
    "cusip": Field(type=str, pattern=r"^[0-9A-Z]{9}$"),
})
async def calculate_price(request: Request) -> JsonResponse:
    body = await request.json()  # Already validated
    # All fields are guaranteed to match schema
    return JsonResponse({"price": 99.948})
```

#### `Field(type, required=False, min_length=None, max_length=None, min_value=None, max_value=None, enum=None, pattern=None)`

Define validation rules for a field.

**Parameters:**

| Parameter    | Type                   | Description                                     |
| ------------ | ---------------------- | ----------------------------------------------- |
| `type`       | `type`                 | Python type (str, int, float, bool, list, dict) |
| `required`   | `bool`                 | Field must be present (default: False)          |
| `min_length` | `int \| None`          | Minimum string length                           |
| `max_length` | `int \| None`          | Maximum string length                           |
| `min_value`  | `int \| float \| None` | Minimum numeric value (inclusive)               |
| `max_value`  | `int \| float \| None` | Maximum numeric value (inclusive)               |
| `enum`       | `list \| None`         | Allowed values (exact match)                    |
| `pattern`    | `str \| None`          | Regex pattern for string validation             |

**Validation Rules:**

**Type Validation:**

```python
Field(type=str)    # Must be string
Field(type=int)    # Must be integer
Field(type=float)  # Must be float (or int coerced to float)
Field(type=bool)   # Must be boolean
Field(type=list)   # Must be list
Field(type=dict)   # Must be dict
```

**String Constraints:**

```python
Field(type=str, min_length=3, max_length=100)
Field(type=str, pattern=r"^[A-Z]{2}\d{7}$")  # CUSIP pattern
```

**Numeric Constraints:**

```python
Field(type=float, min_value=0, max_value=1)      # 0 ≤ x ≤ 1
Field(type=int, min_value=1, max_value=1000000)  # Positive integer
```

**Enum Validation:**

```python
Field(type=int, enum=[1, 2, 4, 12])           # Frequency
Field(type=str, enum=["USD", "EUR", "GBP"])   # Currency
```

**Required vs Optional:**

```python
Field(type=str, required=True)   # Must be present
Field(type=str, required=False)  # Optional (default)
```

**Error Response (400 Bad Request):**

```json
{
  "error": "validation_error",
  "message": "Field 'couponRate' must be between 0 and 1",
  "field": "couponRate"
}
```

#### `@validate_body(schema: dict[str, Field])`

Decorator for validating request body against schema.

**Parameters:**

- `schema`: Dict mapping field names to `Field` validators

**Behavior:**

1. Parse request body as JSON
2. Validate each field against schema
3. If valid: call handler
4. If invalid: return 400 Bad Request with error details

**Notes:**

- Runs before handler
- Unknown fields are allowed (not validated)
- Missing optional fields are ignored
- Missing required fields cause validation error

#### `@validate_query(schema: dict[str, Field])` (PLANNED - v0.2.x)

Decorator for validating query parameters.

**Status:** Placeholder implementation; not yet functional.

**Planned Usage:**

```python
@app.route("/search", methods=["GET"])
@validate_query({
    "q": Field(type=str, required=True, min_length=1),
    "limit": Field(type=int, min_value=1, max_value=100),
})
async def search(request: Request) -> JsonResponse:
    query = request.query_params["q"]
    limit = int(request.query_params.get("limit", "10"))
    return JsonResponse({"results": []})
```

---

## Service Factory API

### Quick Start Factory

```python
from flarelette import create_worker_app

# One-line setup with defaults
app, logger, on_fetch = create_worker_app("bond-valuation", "2025.11")

@app.route("/price", methods=["POST"])
async def calculate_price(request: Request) -> JsonResponse:
    return JsonResponse({"price": 99.948})

# Export for Cloudflare Workers
# (on_fetch is the entry point)
```

#### `create_worker_app(service_name: str, version: str) -> tuple[App, StructuredLogger, Callable]`

Create app with auto-configured middleware and Workers handler.

**Parameters:**

- `service_name`: Service identifier (e.g., `"bond-valuation"`)
- `version`: Service version (e.g., `"2025.11"`)

**Returns:** `(app, logger, on_fetch)` tuple

- `app`: Configured `App` instance
- `logger`: `StructuredLogger` instance
- `on_fetch`: Cloudflare Workers entry point (`async def on_fetch(request) -> Response`)

**Auto-Configuration:**

- Registers `/health` endpoint (returns `{"status": "healthy", "service": "...", "version": "..."}`)
- Configures `LoggingMiddleware` (structured JSON logs)
- Configures `JWTMiddleware` (if `JWT_SECRET_NAME` or `JWT_JWKS_SERVICE_NAME` env vars present)
- Wraps handlers for Cloudflare Workers runtime

**Environment Variables Required:**

```bash
# JWT Configuration (if using auth)
JWT_SECRET_NAME=INTERNAL_JWT_SECRET         # HS512
# OR
JWT_JWKS_SERVICE_NAME=GATEWAY_BINDING      # EdDSA

JWT_ISS=https://gateway.internal
JWT_AUD=bond-math.api
```

---

### Advanced Factory

```python
from flarelette import create_app

# Manual configuration
app, logger = create_app(
    service_name="bond-valuation",
    version="2025.11",
    enable_health_check=True,   # Default: True
    enable_auth=True,            # Default: True (if env vars present)
    enable_logging=True,         # Default: True
)

# Add custom middleware
app.use(CustomMiddleware())

# Convert to Workers handler
from flarelette import create_worker_handler
on_fetch = create_worker_handler(app)
```

#### `create_app(service_name: str, version: str, enable_health_check: bool = True, enable_auth: bool = True, enable_logging: bool = True) -> tuple[App, StructuredLogger]`

Create app with configurable features.

**Parameters:**

- `service_name`: Service identifier
- `version`: Service version
- `enable_health_check`: Auto-register `/health` endpoint (default: True)
- `enable_auth`: Auto-configure JWT middleware (default: True, if env vars present)
- `enable_logging`: Auto-configure logging middleware (default: True)

**Returns:** `(app, logger)` tuple

**Use Cases:**

- Disable health check for non-service apps
- Disable auth for public-only APIs
- Add custom middleware between default middleware

#### `create_worker_handler(app: App) -> Callable`

Create Cloudflare Workers entry point from app.

**Parameters:**

- `app`: Configured `App` instance

**Returns:** `async def on_fetch(request) -> Response`

**Usage:**

```python
app = App()
# ... register routes ...

on_fetch = create_worker_handler(app)
# Export for Workers runtime
```

---

## Logging API

### Structured Logger

```python
from flarelette import create_worker_app

app, logger, on_fetch = create_worker_app("my-service", "1.0")

# Use logger in handlers
@app.route("/calculate", methods=["POST"])
async def calculate(request: Request) -> JsonResponse:
    logger.info("Starting calculation", extra={
        "user_id": get_actor(request).sub,
        "operation": "calculate",
    })

    result = perform_calculation()

    logger.info("Calculation complete", extra={
        "result": result,
        "duration_ms": 123,
    })

    return JsonResponse({"result": result})
```

**Log Methods:**

```python
logger.debug(msg, extra={...})
logger.info(msg, extra={...})
logger.warning(msg, extra={...})
logger.error(msg, extra={...})
logger.critical(msg, extra={...})
```

**Log Format (JSON):**

```json
{
  "timestamp": "2025-11-01T12:34:56.789Z",
  "level": "INFO",
  "message": "Starting calculation",
  "service": "bond-valuation",
  "version": "2025.11",
  "user_id": "auth0|123",
  "operation": "calculate"
}
```

### Logging Middleware

**Auto-configured by `create_worker_app` and `create_app`.**

**Logs:**

- Request start (method, path, request ID)
- Request completion (status, duration)
- Errors (exception details)

**Example Output:**

```json
{"timestamp": "2025-11-01T12:34:56.789Z", "level": "INFO", "message": "Request started", "method": "POST", "path": "/calculate", "request_id": "req-abc123"}
{"timestamp": "2025-11-01T12:34:56.890Z", "level": "INFO", "message": "Request completed", "status": 200, "duration_ms": 101, "request_id": "req-abc123"}
```

---

## Middleware Protocol

### Custom Middleware

```python
from flarelette import Request, Response, Middleware, NextHandler

class CustomMiddleware:
    async def __call__(
        self,
        request: Request,
        next: NextHandler,
    ) -> Response:
        # Before handler
        request.custom_data = "value"

        # Call next middleware/handler
        response = await next(request)

        # After handler
        response.headers["X-Custom-Header"] = "value"

        return response

app.use(CustomMiddleware())
```

**Protocol Definition:**

```python
class Middleware(Protocol):
    async def __call__(
        self,
        request: Request,
        next: NextHandler,
    ) -> Response:
        ...
```

**NextHandler Type:**

```python
NextHandler = Callable[[Request], Awaitable[Response]]
```

**Best Practices:**

1. **Always call `next(request)`** unless short-circuiting (e.g., auth failure)
2. **Keep middleware stateless** (don't store instance data across requests)
3. **Use request attributes** for passing data between middleware
4. **Handle exceptions** or let them bubble to global handler
5. **Log at appropriate level** (debug for detail, info for key events)

---

## Error Handling API

### HTTP Errors

```python
from flarelette.errors import HttpError, NotFoundError, UnauthorizedError, ForbiddenError

@app.route("/users/:id", methods=["GET"])
async def get_user(request: Request) -> JsonResponse:
    user_id = request.path_params["id"]  # Future: path params

    user = await fetch_user(user_id)
    if user is None:
        raise NotFoundError(f"User {user_id} not found")

    actor = get_actor(request)
    if not can_access_user(actor, user):
        raise ForbiddenError("Cannot access this user")

    return JsonResponse({"user": user})
```

**Error Classes:**

#### `HttpError(message: str, status: int)`

Base class for HTTP errors.

**Parameters:**

- `message`: Error message (user-facing)
- `status`: HTTP status code

**Response Format:**

```json
{
  "error": "http_error",
  "message": "Error message here"
}
```

#### `BadRequestError(message: str)`

400 Bad Request (invalid input).

#### `UnauthorizedError(message: str)`

401 Unauthorized (missing/invalid authentication).

#### `ForbiddenError(message: str)`

403 Forbidden (valid auth, insufficient permissions).

#### `NotFoundError(message: str)`

404 Not Found (resource doesn't exist).

#### `InternalServerError(message: str)`

500 Internal Server Error (unhandled exception).

**Global Error Handler:**

- Catches all `HttpError` exceptions
- Returns JSON response with error details
- Logs error with stack trace (500 errors only)
- Never leaks sensitive details

---

## Type Definitions

### Request Types

```python
from flarelette_jwt.env import ClaimsDict

class Request:
    method: str
    url: str
    path: str
    headers: dict[str, str]
    query_params: dict[str, str]
    path_params: dict[str, str]  # Future: v0.2.x
    _jwt_payload: ClaimsDict | None  # dict[str, JwtValue]

    async def json(self) -> Any
```

### Response Types

```python
class Response:
    body: str
    status: int
    headers: dict[str, str]

    def to_workers_response(self) -> Any

class JsonResponse(Response):
    def __init__(self, data: Any, status: int = 200, headers: dict[str, str] | None = None)
```

### Auth Types

```python
from flarelette_jwt.env import ActorClaim, JwtPayload, AlgType

# ActorClaim is TypedDict from flarelette_jwt.env:
# ActorClaim(TypedDict, total=False):
#     sub: str
#     act: dict[str, JwtValue]  # Nested ActorClaim (recursive)
#
# Extended by flarelette with:
#     iss: str              # Original issuer
#     perms: list[str]      # Permissions/scopes
#     role: str | None      # User role
#     org: str | None       # Organization ID
#     uid: str | None       # Internal user ID

@dataclass
class InternalJWT:
    """Extends JwtPayload from flarelette_jwt.env"""
    iss: str
    sub: str
    aud: str
    exp: int
    rid: str
    act: ActorClaim       # From flarelette_jwt.env
```

### Middleware Types

```python
Middleware = Callable[[Request, NextHandler], Awaitable[Response]]
NextHandler = Callable[[Request], Awaitable[Response]]
```

### JWT Types (from flarelette_jwt.env)

```python
AlgType = Literal["HS512", "EdDSA"]
JwtValue = str | int | float | bool | list[str] | dict[str, Any] | None
ClaimsDict = dict[str, JwtValue]
```

---

## Migration from v0.1.2

### Breaking Changes

**JWT Configuration:**

- Old: `INTERNAL_JWT_SECRET_CURRENT`, `INTERNAL_JWT_SECRET_PREVIOUS`
- New: `JWT_SECRET_NAME` (or `JWT_JWKS_SERVICE_NAME` for EdDSA)

**JWT Middleware:**

- Old: `JWTMiddleware(secret, audience, previous_secret)`
- New: `JWTMiddleware(jwt_kit, audience)`

**Dependencies:**

- New: Requires `flarelette-jwt>=0.1.0`

### Migration Steps

1. **Install new dependency:**

   ```bash
   pip install flarelette-jwt>=0.1.0
   ```

2. **Update environment variables:**

   ```bash
   # Old
   INTERNAL_JWT_SECRET_CURRENT=...
   INTERNAL_JWT_SECRET_PREVIOUS=...

   # New (HS512)
   JWT_SECRET_NAME=INTERNAL_JWT_SECRET
   JWT_ISS=https://gateway.internal
   JWT_AUD=bond-math.api

   # OR New (EdDSA)
   JWT_JWKS_SERVICE_NAME=GATEWAY_BINDING
   JWT_ISS=https://gateway.internal
   JWT_AUD=bond-math.api
   ```

3. **Update code (if manual configuration):**

   ```python
   # Old
   from flarelette.auth import JWTMiddleware
   app.use(JWTMiddleware(secret, audience, previous_secret))

   # New
   from flarelette.auth import JWTMiddleware
   from flarelette_jwt import JWTKit

   jwt_kit = JWTKit.from_env()
   app.use(JWTMiddleware(jwt_kit, audience))
   ```

4. **Test thoroughly:**
   - Verify tokens from gateway
   - Check authorization decorators
   - Validate error responses

### Backward Compatibility

**None.** v0.2.0 is a clean break from v0.1.2.

**Rationale:** No production customers yet; cleaner API for the future.

---

## Examples

### Minimal Service

```python
from flarelette import create_worker_app, Request, JsonResponse

app, logger, on_fetch = create_worker_app("hello", "1.0")

@app.route("/hello", methods=["GET"])
async def hello(request: Request) -> JsonResponse:
    return JsonResponse({"message": "Hello, world!"})
```

### Authenticated Service

```python
from flarelette import create_worker_app, Request, JsonResponse, Field, validate_body
from flarelette.auth import require_scopes, get_actor

app, logger, on_fetch = create_worker_app("bond-valuation", "2025.11")

@app.route("/price", methods=["POST"])
@require_scopes("valuation:write")
@validate_body({
    "settlementDate": Field(type=str, required=True),
    "couponRate": Field(type=float, min_value=0, max_value=1),
})
async def calculate_price(request: Request) -> JsonResponse:
    actor = get_actor(request)
    body = await request.json()

    logger.info("Calculating price", extra={
        "user_id": actor.sub,
        "organization": actor.org,
    })

    price = perform_calculation(body)

    return JsonResponse({
        "price": price,
        "settlement_date": body["settlementDate"],
    })
```

### Custom Middleware

```python
from flarelette import App, Request, Response, create_worker_handler

app = App()

class TimingMiddleware:
    async def __call__(self, request: Request, next):
        import time
        start = time.time()

        response = await next(request)

        duration_ms = (time.time() - start) * 1000
        response.headers["X-Response-Time"] = f"{duration_ms:.2f}ms"

        return response

app.use(TimingMiddleware())

@app.route("/data", methods=["GET"])
async def get_data(request: Request) -> JsonResponse:
    return JsonResponse({"data": [1, 2, 3]})

on_fetch = create_worker_handler(app)
```

---

## Performance Notes

### Token Verification

- **EdDSA (Ed25519)**: ~5ms per verification
- **HS512**: ~1ms per verification
- **JWKS fetch**: Cached for 5 minutes

**Recommendation:** Use EdDSA for security, HS512 for high-throughput services.

### Route Matching

- **Current**: O(n) linear search
- **Planned (v0.3.0)**: O(1) hash table lookup

**Recommendation:** Keep route count reasonable (<100 routes per service).

### Middleware Overhead

- **Per middleware**: <1ms
- **Typical chain (3 middleware)**: ~3ms

**Recommendation:** Use middleware sparingly; combine functionality where possible.

---

## Security Recommendations

### Token Handling

1. **Never log tokens**: Sensitive data
2. **Use EdDSA when possible**: Better security properties
3. **Keep TTL short**: 5-15 minutes
4. **Validate audience**: Prevent token reuse across services
5. **Use service bindings**: Avoid HTTP JWKS URLs in production

### Error Messages

1. **Generic auth errors**: "Invalid or expired token"
2. **No detail leakage**: Don't expose token structure
3. **Log internally**: Full error details in logs, not responses

### Scope Design

1. **Least privilege**: Narrow scopes per route
2. **Clear naming**: `resource:action` format (e.g., `valuation:write`)
3. **Validate at gateway**: Don't trust incoming scopes
4. **Document scopes**: Maintain scope registry

### Key Rotation

1. **Regular rotation**: Every 90 days minimum
2. **Grace period**: Keep old key in JWKS for 15 minutes (max TTL)
3. **Monitor failures**: Alert on signature verification spikes
4. **Automate**: Use secrets management (e.g., Cloudflare Secrets)
