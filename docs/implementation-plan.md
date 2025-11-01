# Flarelette v0.2.0 Implementation Plan

**Status**: Draft for Review
**Version**: 0.2.0 (Target)
**Date**: 2025-11-01

---

## Overview

This document outlines the implementation plan for migrating flarelette from v0.1.2 (embedded JWT) to v0.2.0 (flarelette-jwt integration).

**Key Objectives:**

1. Extract flarelette from bond-math monorepo to standalone repository
2. Replace embedded JWT implementation with `flarelette-jwt` integration
3. Maintain API compatibility where possible (clean break for breaking changes)
4. Achieve production readiness with comprehensive testing
5. Create clear documentation and migration guide

---

## Repository Structure (Target)

```
C:\Users\chris\git\flarelette\
├── src/
│   └── flarelette/
│       ├── __init__.py           # Public API exports
│       ├── app.py                # App core (preserve)
│       ├── router.py             # Router (preserve)
│       ├── middleware.py         # Middleware protocol (preserve)
│       ├── request.py            # Request wrapper (preserve)
│       ├── response.py           # Response builders (preserve)
│       ├── validation.py         # Field validation (preserve)
│       ├── auth.py               # JWT integration (REWRITE)
│       ├── errors.py             # Error hierarchy (preserve)
│       ├── logging.py            # Structured logging (preserve)
│       ├── service.py            # Service factory (UPDATE)
│       └── py.typed              # Type marker (preserve)
├── tests/
│   ├── __init__.py
│   ├── test_app.py               # App tests (preserve)
│   ├── test_router.py            # Router tests (preserve)
│   ├── test_request.py           # Request tests (NEW)
│   ├── test_response.py          # Response tests (preserve)
│   ├── test_validation.py        # Validation tests (preserve)
│   ├── test_auth.py              # Auth tests (REWRITE)
│   ├── test_service.py           # Service factory tests (NEW)
│   └── fixtures.py               # Shared fixtures (NEW)
├── docs/
│   ├── images/                   # Logos (exists)
│   ├── architecture.md           # Architecture doc (NEW)
│   ├── api-design.md             # API design (NEW)
│   ├── jwt-integration.md        # JWT integration guide (NEW)
│   ├── implementation-plan.md    # This document (NEW)
│   └── migration-guide.md        # v0.1.2 → v0.2.0 guide (NEW)
├── examples/
│   ├── minimal/                  # Minimal service (NEW)
│   ├── authenticated/            # Full auth example (NEW)
│   └── custom-middleware/        # Custom middleware (NEW)
├── pyproject.toml                # Project config (UPDATE)
├── README.md                     # Main documentation (UPDATE)
├── CONTRIBUTING.md               # Contribution guide (NEW)
├── LICENSE                       # MIT license (NEW)
├── .gitignore                    # Git ignore (NEW)
└── .github/
    └── workflows/
        └── ci.yml                # GitHub Actions CI (NEW)
```

---

## Implementation Phases

### Phase 1: Repository Setup (Day 1)

**Objective:** Establish standalone repository with project infrastructure.

#### 1.1 Copy Core Framework Files

**Source:** `C:\Users\chris\git\bond-math\libs\flarelette\src\flarelette\`

**Destination:** `C:\Users\chris\git\flarelette\src\flarelette\`

**Files to Copy (Preserve As-Is):**

- ✅ `__init__.py` (will update exports later)
- ✅ `app.py` (no changes needed)
- ✅ `router.py` (no changes needed)
- ✅ `middleware.py` (no changes needed)
- ✅ `request.py` (no changes needed)
- ✅ `response.py` (no changes needed)
- ✅ `validation.py` (no changes needed)
- ✅ `errors.py` (no changes needed)
- ✅ `logging.py` (no changes needed)
- ✅ `py.typed` (no changes needed)

**Files to Copy (Will Modify):**

- 🔄 `auth.py` (Phase 2 - complete rewrite)
- 🔄 `service.py` (Phase 2 - update JWT configuration)

#### 1.2 Copy Test Files

**Source:** `C:\Users\chris\git\bond-math\libs\flarelette\tests\`

**Destination:** `C:\Users\chris\git\flarelette\tests\`

**Files to Copy (Preserve As-Is):**

- ✅ `test_app.py`
- ✅ `test_router.py`
- ✅ `test_response.py`
- ✅ `test_validation.py`

**Files to Copy (Will Rewrite):**

- 🔄 `test_auth.py` (Phase 3 - rewrite for new JWT integration)

**Files to Create:**

- 🆕 `test_request.py` (Phase 3 - test request wrapper)
- 🆕 `test_service.py` (Phase 3 - test service factory)
- 🆕 `fixtures.py` (Phase 3 - shared test fixtures)

#### 1.3 Create Project Configuration

**File:** `pyproject.toml`

```toml
[project]
name = "flarelette"
version = "0.2.0"
description = "Lightweight API framework for Cloudflare Python Workers"
authors = [
    {name = "Chris Lyons", email = "chris@chrislyons.dev"}
]
readme = "README.md"
requires-python = ">=3.11"
license = {text = "MIT"}
keywords = ["cloudflare", "workers", "api", "framework", "jwt", "edge"]
classifiers = [
    "Development Status :: 4 - Beta",
    "Intended Audience :: Developers",
    "License :: OSI Approved :: MIT License",
    "Programming Language :: Python :: 3.11",
    "Programming Language :: Python :: 3.12",
    "Topic :: Internet :: WWW/HTTP :: HTTP Servers",
    "Topic :: Software Development :: Libraries :: Application Frameworks",
]

dependencies = [
    "python-json-logger>=2.0.0",
    "flarelette-jwt>=0.1.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "pytest-asyncio>=0.21.0",
    "pytest-cov>=4.1.0",
    "black>=23.0.0",
    "ruff>=0.1.0",
    "mypy>=1.7.0",
]

[project.urls]
Homepage = "https://github.com/chrislyons-dev/flarelette"
Documentation = "https://github.com/chrislyons-dev/flarelette/blob/main/README.md"
Repository = "https://github.com/chrislyons-dev/flarelette"
Issues = "https://github.com/chrislyons-dev/flarelette/issues"

[build-system]
requires = ["setuptools>=68.0.0", "wheel"]
build-backend = "setuptools.build_meta"

[tool.setuptools]
packages = ["flarelette"]
package-dir = {"" = "src"}

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
python_files = "test_*.py"
addopts = "-v --tb=short --cov=src/flarelette --cov-report=term-missing"

[tool.coverage.run]
source = ["src"]
omit = ["*/tests/*", "*/test_*.py"]

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "def __repr__",
    "raise AssertionError",
    "raise NotImplementedError",
    "if __name__ == .__main__.:",
    "if TYPE_CHECKING:",
]

[tool.black]
line-length = 100
target-version = ["py311"]

[tool.ruff]
line-length = 100
target-version = "py311"
select = ["E", "W", "F", "I", "B", "C4", "UP"]
ignore = ["E501"]

[tool.mypy]
python_version = "3.11"
strict = true
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
```

#### 1.4 Create Git Configuration

**File:** `.gitignore`

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg
MANIFEST

# Testing
.pytest_cache/
.coverage
.coverage.*
htmlcov/
.tox/
.nox/

# Type checking
.mypy_cache/
.dmypy.json
dmypy.json

# IDEs
.vscode/
.idea/
*.swp
*.swo
*~

# Environment
.env
.venv
env/
venv/
ENV/
env.bak/
venv.bak/

# OS
.DS_Store
Thumbs.db

# Notes (temporary working directory)
notes/
```

#### 1.5 Create README

**File:** `README.md`

Create comprehensive README with:

- Project overview and tagline
- Quick start example
- Installation instructions
- Configuration guide
- API overview
- Links to detailed documentation
- Examples
- Contributing guidelines

_(Detailed content based on style-guide.md and tone-of-voice.md)_

#### 1.6 Create License

**File:** `LICENSE`

```
MIT License

Copyright (c) 2025 Chris Lyons

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

### Phase 2: JWT Integration (Days 2-3)

**Objective:** Replace embedded JWT with flarelette-jwt integration.

#### 2.1 Rewrite `auth.py`

**Location:** `src/flarelette/auth.py`

**Current Size:** 342 lines (embedded HMAC implementation)

**Target Size:** ~150 lines (JWT kit integration)

**Components to Preserve:**

- Public API: `get_actor()`, `require_scopes()`
- `InternalJWT` dataclass (extends JwtPayload from flarelette_jwt.env)

**Components to Remove:**

- Manual base64url encoding/decoding
- HMAC-SHA256 implementation
- Dual-secret rotation logic (handled by jwt-kit)
- Token parsing logic
- Custom ActorClaim dataclass (use TypedDict from flarelette_jwt.env)

**Components to Add:**

- `require_roles()` decorator (new)
- Integration with `JWTKit` from `flarelette-jwt`
- Import ActorClaim from `flarelette_jwt.env`

**Implementation:**

```python
"""JWT authentication middleware and authorization decorators."""

from functools import wraps
from typing import Any, Callable
from dataclasses import dataclass

from flarelette_jwt import JWTKit
from flarelette_jwt.env import ActorClaim, JwtPayload

from .errors import UnauthorizedError, ForbiddenError
from .middleware import Middleware, NextHandler
from .request import Request
from .response import Response, JsonResponse

# ActorClaim is TypedDict from flarelette_jwt.env:
# class ActorClaim(TypedDict, total=False):
#     sub: str                          # Service/user identifier
#     act: dict[str, JwtValue]          # Nested ActorClaim (recursive)
#
# Extended by flarelette with custom fields:
# - iss: str                            # Original issuer
# - perms: list[str]                    # User permissions/scopes
# - role: str | None                    # User role
# - org: str | None                     # Organization ID
# - uid: str | None                     # Internal user ID


@dataclass
class InternalJWT:
    """
    Internal JWT structure (gateway-minted).

    Extends JwtPayload from flarelette_jwt.env.
    Services receive these tokens from the gateway after token exchange.
    """

    iss: str              # Issuer (gateway)
    sub: str              # Subject (service or user)
    aud: str              # Audience (service or mesh)
    exp: int              # Expiration timestamp
    rid: str              # Request ID (correlation)
    act: ActorClaim       # Actor (user context) - from flarelette_jwt.env


class JWTMiddleware:
    """
    Middleware for verifying internal JWTs using flarelette-jwt.

    Extracts Bearer token from Authorization header, verifies it using JWTKit,
    and stores claims in request._jwt_payload. Returns 401 Unauthorized if
    verification fails.
    """

    def __init__(self, jwt_kit: JWTKit, audience: str):
        """
        Initialize JWT middleware.

        Args:
            jwt_kit: Configured JWTKit instance from flarelette-jwt package
            audience: Expected audience claim value (e.g., "bond-math.api")
        """
        self.jwt_kit = jwt_kit
        self.audience = audience

    async def __call__(self, request: Request, next: NextHandler) -> Response:
        """
        Verify JWT and call next handler.

        Args:
            request: Incoming request
            next: Next handler in chain

        Returns:
            Response from handler or 401 Unauthorized
        """
        # Extract Bearer token
        auth_header = request.headers.get("authorization", "")
        if not auth_header.startswith("Bearer "):
            return JsonResponse(
                {"error": "unauthorized", "message": "Invalid or expired token"},
                status=401,
            )

        token = auth_header[7:]  # Strip "Bearer "

        # Verify token using JWTKit
        payload = await self.jwt_kit.verify(
            token,
            issuer=self.jwt_kit.config.issuer,
            audience=self.audience,
        )

        # Fail-silent: return 401 if verification failed
        if payload is None:
            return JsonResponse(
                {"error": "unauthorized", "message": "Invalid or expired token"},
                status=401,
            )

        # Store claims in request
        request._jwt_payload = payload

        # Call next handler
        return await next(request)


def get_actor(request: Request) -> ActorClaim:
    """
    Extract actor claim from verified JWT.

    Args:
        request: Request with verified JWT (must have passed through JWTMiddleware)

    Returns:
        ActorClaim (TypedDict) with user context from flarelette_jwt.env

    Raises:
        RuntimeError: If JWT not present (middleware not configured)
    """
    payload = getattr(request, "_jwt_payload", None)
    if payload is None:
        raise RuntimeError("JWT not present; ensure JWTMiddleware is configured")

    act = payload.get("act", {})
    if not isinstance(act, dict):
        raise RuntimeError(f"Invalid actor claim format: {type(act)}")

    # Extract nested act claim (RFC 8693 recursive structure)
    nested_act = act.get("act", {})

    # Return ActorClaim TypedDict with extended fields
    return {
        "sub": act.get("sub", nested_act.get("sub", "")),
        "act": nested_act,  # Preserve nested structure
        # Extended fields (custom to flarelette):
        "iss": nested_act.get("iss", ""),
        "perms": nested_act.get("perms", []),
        "role": nested_act.get("role"),
        "org": nested_act.get("org"),
        "uid": nested_act.get("uid"),
    }


def require_scopes(*scopes: str) -> Callable:
    """
    Decorator requiring all specified scopes to access route.

    Args:
        *scopes: One or more required scope strings

    Returns:
        Decorator function

    Example:
        @app.route("/valuation/run", methods=["POST"])
        @require_scopes("valuation:write")
        async def run_valuation(request: Request) -> JsonResponse:
            return JsonResponse({"status": "running"})
    """

    def decorator(handler: Callable) -> Callable:
        @wraps(handler)
        async def wrapper(request: Request) -> Response:
            actor = get_actor(request)

            # Check if actor has all required scopes
            missing = set(scopes) - set(actor.perms)
            if missing:
                return JsonResponse(
                    {"error": "forbidden", "message": "Insufficient permissions"},
                    status=403,
                )

            return await handler(request)

        return wrapper

    return decorator


def require_roles(*roles: str) -> Callable:
    """
    Decorator requiring at least one of the specified roles to access route.

    Args:
        *roles: One or more allowed role strings

    Returns:
        Decorator function

    Example:
        @app.route("/reports", methods=["GET"])
        @require_roles("analyst", "admin")
        async def list_reports(request: Request) -> JsonResponse:
            return JsonResponse({"reports": []})
    """

    def decorator(handler: Callable) -> Callable:
        @wraps(handler)
        async def wrapper(request: Request) -> Response:
            actor = get_actor(request)

            # Check if actor has at least one required role
            if actor.role is None or actor.role not in roles:
                return JsonResponse(
                    {"error": "forbidden", "message": "Insufficient permissions"},
                    status=403,
                )

            return await handler(request)

        return wrapper

    return decorator
```

**Size:** ~150 lines (56% reduction from 342 lines)

**Key Changes:**

- Remove embedded crypto (342 → 150 lines)
- Delegate to `JWTKit.verify()`
- Preserve `ActorClaim` and `InternalJWT` structures
- Add `require_roles()` decorator
- Maintain fail-silent pattern

#### 2.2 Update `service.py`

**Location:** `src/flarelette/service.py`

**Changes:**

- Replace manual JWT secret reading with `JWTKit.from_env()`
- Remove dual-secret logic (handled by jwt-kit)
- Update middleware initialization

**Before:**

```python
# Old (lines ~120-140)
jwt_secret = os.environ.get("INTERNAL_JWT_SECRET_CURRENT") or \
             os.environ.get("INTERNAL_JWT_SECRET")
jwt_previous = os.environ.get("INTERNAL_JWT_SECRET_PREVIOUS")

if jwt_secret:
    app.use(JWTMiddleware(jwt_secret, f"svc-{service_name}", jwt_previous))
```

**After:**

```python
# New
from flarelette_jwt import JWTKit

# Auto-detect JWT configuration from environment
try:
    jwt_kit = JWTKit.from_env()
    app.use(JWTMiddleware(jwt_kit, audience=f"svc-{service_name}"))
except RuntimeError:
    # JWT configuration not present; skip JWT middleware
    pass
```

**Lines Changed:** ~20-30 lines in `service.py`

#### 2.3 Update `__init__.py`

**Location:** `src/flarelette/__init__.py`

**Changes:**

- Add `require_roles` to exports
- Update version to `0.2.0`

**Before:**

```python
__all__ = [
    # ... existing exports
    "require_scopes",
]
```

**After:**

```python
__all__ = [
    # ... existing exports
    "require_scopes",
    "require_roles",  # New
]

__version__ = "0.2.0"
```

---

### Phase 3: Testing (Days 4-5)

**Objective:** Achieve 90%+ test coverage with comprehensive test suite.

#### 3.1 Create Test Fixtures

**File:** `tests/fixtures.py`

```python
"""Shared test fixtures for flarelette tests."""

import os
import pytest
from flarelette_jwt import JWTKit, sign


@pytest.fixture
def jwt_config():
    """Configure JWT environment for testing."""
    # Set test environment variables
    os.environ["JWT_ISS"] = "https://test.internal"
    os.environ["JWT_AUD"] = "test-service"
    os.environ["JWT_SECRET_NAME"] = "TEST_SECRET"
    os.environ["TEST_SECRET"] = "a" * 64  # 64-byte secret
    os.environ["JWT_LEEWAY_SECONDS"] = "90"

    yield

    # Cleanup
    for key in ["JWT_ISS", "JWT_AUD", "JWT_SECRET_NAME", "TEST_SECRET", "JWT_LEEWAY_SECONDS"]:
        os.environ.pop(key, None)


@pytest.fixture
def jwt_kit(jwt_config):
    """Create JWTKit for testing."""
    return JWTKit.from_env()


@pytest.fixture
async def create_test_token(jwt_kit):
    """Factory for creating test tokens."""
    async def _create(payload: dict, **kwargs):
        return await sign(
            payload,
            iss="https://test.internal",
            aud="test-service",
            ttl_seconds=kwargs.get("ttl_seconds", 3600),
        )

    return _create


class MockRequest:
    """Mock Cloudflare Workers request for testing."""

    def __init__(self, method="GET", path="/", headers=None, body=None):
        self.method = method.upper()
        self.path = path
        self.url = f"https://test.example.com{path}"
        self.headers = headers or {}
        self._body = body
        self._jwt_payload = None

    async def json(self):
        """Return JSON body."""
        import json

        if self._body is None:
            raise ValueError("No body")
        return json.loads(self._body)
```

#### 3.2 Rewrite `test_auth.py`

**File:** `tests/test_auth.py`

**Scope:** Test JWT middleware, authorization decorators, actor extraction

**Test Cases:**

1. Valid token verification
2. Missing Authorization header
3. Malformed Authorization header
4. Invalid token (bad signature)
5. Expired token
6. Wrong audience
7. Wrong issuer
8. Actor extraction
9. Scope-based authorization (all present)
10. Scope-based authorization (missing scope)
11. Role-based authorization (allowed role)
12. Role-based authorization (wrong role)
13. Role-based authorization (no role)
14. Combined authorization (scopes + roles)

**Example Tests:**

```python
import pytest
from flarelette import App, Request, JsonResponse
from flarelette.auth import JWTMiddleware, get_actor, require_scopes, require_roles
from tests.fixtures import jwt_kit, create_test_token, MockRequest


async def test_valid_token(jwt_kit, create_test_token):
    """Verify valid token is accepted."""
    app = App()
    app.use(JWTMiddleware(jwt_kit, audience="test-service"))

    @app.route("/protected", methods=["GET"])
    async def protected(request: Request) -> JsonResponse:
        return JsonResponse({"message": "success"})

    token = await create_test_token({
        "sub": "user123",
        "act": {"sub": "user123", "perms": ["read"]},
    })

    request = MockRequest(headers={"Authorization": f"Bearer {token}"})
    response = await app.handle_request(request)

    assert response.status == 200


async def test_missing_token(jwt_kit):
    """Verify missing token is rejected."""
    app = App()
    app.use(JWTMiddleware(jwt_kit, audience="test-service"))

    @app.route("/protected", methods=["GET"])
    async def protected(request: Request) -> JsonResponse:
        return JsonResponse({"message": "success"})

    request = MockRequest(headers={})
    response = await app.handle_request(request)

    assert response.status == 401


async def test_require_scopes(jwt_kit, create_test_token):
    """Verify scope-based authorization."""
    app = App()
    app.use(JWTMiddleware(jwt_kit, audience="test-service"))

    @app.route("/data", methods=["GET"])
    @require_scopes("read:data")
    async def get_data(request: Request) -> JsonResponse:
        return JsonResponse({"data": []})

    token = await create_test_token({
        "sub": "user123",
        "act": {"sub": "user123", "perms": ["read:data"]},
    })

    request = MockRequest(headers={"Authorization": f"Bearer {token}"})
    response = await app.handle_request(request)

    assert response.status == 200
```

**Target Coverage:** 90%+ of `auth.py`

#### 3.3 Create `test_service.py`

**File:** `tests/test_service.py`

**Scope:** Test service factory functions

**Test Cases:**

1. `create_app` with defaults
2. `create_app` with disabled features
3. `create_worker_app` returns correct tuple
4. Health check endpoint registered
5. JWT middleware auto-configured
6. Logging middleware configured

#### 3.4 Create `test_request.py`

**File:** `tests/test_request.py`

**Scope:** Test request wrapper

**Test Cases:**

1. JSON parsing
2. Header access (case-insensitive)
3. Query parameter parsing
4. URL/path properties

#### 3.5 Update Existing Tests

**Files:** `test_app.py`, `test_router.py`, `test_response.py`, `test_validation.py`

**Changes:**

- Update imports if needed
- Ensure compatibility with new JWT middleware
- Add any missing test cases

---

### Phase 4: Documentation (Days 6-7)

**Objective:** Create comprehensive, production-ready documentation.

#### 4.1 Update README.md

**File:** `README.md`

**Sections:**

1. Header with logo
2. Tagline: "Secure API toolkit for the edge"
3. Quick start (5-line example)
4. Features (security-first, minimal, type-safe)
5. Installation
6. Configuration (environment variables)
7. Usage examples
8. API overview (links to detailed docs)
9. Testing
10. Contributing
11. License

**Style:**

- Use notes/tone-of-voice.md guidelines
- Clear, concise, security-conscious
- Code examples for common patterns
- Link to detailed documentation

#### 4.2 Create Migration Guide

**File:** `docs/migration-guide.md`

**Sections:**

1. Overview of changes (v0.1.2 → v0.2.0)
2. Breaking changes
3. Environment variable mapping
4. Code changes required
5. Testing migration
6. Rollout strategy
7. Troubleshooting

#### 4.3 Create Examples

**Directory:** `examples/`

**Example 1: Minimal Service**

```
examples/minimal/
├── src/
│   └── main.py          # Simple service with health check
├── wrangler.toml         # Cloudflare Workers config
└── README.md             # Usage instructions
```

**Example 2: Authenticated Service**

```
examples/authenticated/
├── src/
│   └── main.py          # Service with JWT auth, scopes, roles
├── wrangler.toml
└── README.md
```

**Example 3: Custom Middleware**

```
examples/custom-middleware/
├── src/
│   ├── main.py          # Service with custom middleware
│   └── middleware.py    # Custom middleware implementation
├── wrangler.toml
└── README.md
```

#### 4.4 Create CONTRIBUTING.md

**File:** `CONTRIBUTING.md`

**Sections:**

1. How to contribute
2. Development setup
3. Running tests
4. Code style guidelines
5. Commit message format
6. Pull request process
7. Security disclosure process

---

### Phase 5: CI/CD (Day 8)

**Objective:** Set up automated testing and quality gates.

#### 5.1 Create GitHub Actions Workflow

**File:** `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12"]

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[dev]"

      - name: Run tests with coverage
        run: |
          pytest --cov=src/flarelette --cov-report=xml --cov-report=term

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v4
        with:
          file: ./coverage.xml

  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[dev]"

      - name: Run black
        run: black --check src tests

      - name: Run ruff
        run: ruff check src tests

      - name: Run mypy
        run: mypy src/flarelette
```

---

### Phase 6: Publishing (Day 9)

**Objective:** Publish v0.2.0 to PyPI.

#### 6.1 Build Distribution

```bash
python -m pip install --upgrade build
python -m build
```

**Output:**

- `dist/flarelette-0.2.0.tar.gz`
- `dist/flarelette-0.2.0-py3-none-any.whl`

#### 6.2 Test on TestPyPI

```bash
python -m pip install --upgrade twine
python -m twine upload --repository testpypi dist/*
```

**Test Installation:**

```bash
pip install --index-url https://test.pypi.org/simple/ flarelette==0.2.0
```

#### 6.3 Publish to PyPI

```bash
python -m twine upload dist/*
```

**Verify:**

```bash
pip install flarelette==0.2.0
```

---

## File-by-File Changes

### Files to Copy Unchanged

| Source (bond-math)                             | Destination (flarelette)       | Status  |
| ---------------------------------------------- | ------------------------------ | ------- |
| `libs/flarelette/src/flarelette/app.py`        | `src/flarelette/app.py`        | ✅ Copy |
| `libs/flarelette/src/flarelette/router.py`     | `src/flarelette/router.py`     | ✅ Copy |
| `libs/flarelette/src/flarelette/middleware.py` | `src/flarelette/middleware.py` | ✅ Copy |
| `libs/flarelette/src/flarelette/request.py`    | `src/flarelette/request.py`    | ✅ Copy |
| `libs/flarelette/src/flarelette/response.py`   | `src/flarelette/response.py`   | ✅ Copy |
| `libs/flarelette/src/flarelette/validation.py` | `src/flarelette/validation.py` | ✅ Copy |
| `libs/flarelette/src/flarelette/errors.py`     | `src/flarelette/errors.py`     | ✅ Copy |
| `libs/flarelette/src/flarelette/logging.py`    | `src/flarelette/logging.py`    | ✅ Copy |
| `libs/flarelette/src/flarelette/py.typed`      | `src/flarelette/py.typed`      | ✅ Copy |
| `libs/flarelette/tests/test_app.py`            | `tests/test_app.py`            | ✅ Copy |
| `libs/flarelette/tests/test_router.py`         | `tests/test_router.py`         | ✅ Copy |
| `libs/flarelette/tests/test_response.py`       | `tests/test_response.py`       | ✅ Copy |
| `libs/flarelette/tests/test_validation.py`     | `tests/test_validation.py`     | ✅ Copy |

### Files to Modify

| Source (bond-math)                           | Destination (flarelette)     | Changes                              |
| -------------------------------------------- | ---------------------------- | ------------------------------------ |
| `libs/flarelette/src/flarelette/__init__.py` | `src/flarelette/__init__.py` | Add `require_roles`, update version  |
| `libs/flarelette/src/flarelette/auth.py`     | `src/flarelette/auth.py`     | Complete rewrite (342 → 150 lines)   |
| `libs/flarelette/src/flarelette/service.py`  | `src/flarelette/service.py`  | Update JWT configuration (~20 lines) |
| `libs/flarelette/tests/test_auth.py`         | `tests/test_auth.py`         | Rewrite for new JWT integration      |

### Files to Create

| File                                     | Description                     |
| ---------------------------------------- | ------------------------------- |
| `pyproject.toml`                         | Project configuration           |
| `README.md`                              | Main documentation              |
| `LICENSE`                                | MIT license                     |
| `.gitignore`                             | Git ignore rules                |
| `CONTRIBUTING.md`                        | Contribution guide              |
| `docs/architecture.md`                   | Architecture documentation      |
| `docs/api-design.md`                     | API design documentation        |
| `docs/jwt-integration.md`                | JWT integration guide           |
| `docs/implementation-plan.md`            | This document                   |
| `docs/migration-guide.md`                | v0.1.2 → v0.2.0 migration guide |
| `tests/fixtures.py`                      | Shared test fixtures            |
| `tests/test_request.py`                  | Request wrapper tests           |
| `tests/test_service.py`                  | Service factory tests           |
| `examples/minimal/src/main.py`           | Minimal service example         |
| `examples/authenticated/src/main.py`     | Authenticated service example   |
| `examples/custom-middleware/src/main.py` | Custom middleware example       |
| `.github/workflows/ci.yml`               | GitHub Actions CI workflow      |

---

## Validation Checklist

### Before Implementation

- [x] Review architecture documentation
- [x] Review API design documentation
- [x] Review JWT integration guide
- [x] Approve implementation plan

### During Implementation

- [ ] All tests pass (pytest)
- [ ] Coverage ≥90% (pytest-cov)
- [ ] Type checking passes (mypy)
- [ ] Linting passes (black, ruff)
- [ ] Documentation complete
- [ ] Examples functional

### Before Publishing

- [ ] Manual testing on Cloudflare Workers
- [ ] Integration testing with flarelette-jwt
- [ ] Performance testing (bundle size, latency)
- [ ] Security review (token handling, error messages)
- [ ] Documentation review (clarity, completeness)
- [ ] Example services functional

### After Publishing

- [ ] PyPI package installable
- [ ] Documentation links correct
- [ ] GitHub repository public
- [ ] CI/CD pipeline functional
- [ ] Version tags created

---

## Risk Mitigation

### Risk: Breaking Existing Services

**Mitigation:**

- No backward compatibility requirement (clean break)
- Clear migration guide
- Example migrations
- Parallel testing period

### Risk: flarelette-jwt API Changes

**Mitigation:**

- Pin to minor version (`flarelette-jwt>=0.1.0,<0.2.0`)
- Monitor upstream changes
- Coordinate releases if needed

### Risk: Performance Regression

**Mitigation:**

- Benchmark token verification (EdDSA vs HS512)
- Measure bundle size
- Load testing before production

### Risk: Incomplete Documentation

**Mitigation:**

- Comprehensive docs before code
- User review period
- Examples for all patterns

---

## Timeline

| Phase     | Duration   | Deliverables                             |
| --------- | ---------- | ---------------------------------------- |
| 1         | 1 day      | Repository setup, project structure      |
| 2         | 2 days     | JWT integration (auth.py, service.py)    |
| 3         | 2 days     | Testing (90%+ coverage)                  |
| 4         | 2 days     | Documentation (README, guides, examples) |
| 5         | 1 day      | CI/CD setup                              |
| 6         | 1 day      | Publishing to PyPI                       |
| **Total** | **9 days** | **Production-ready v0.2.0**              |

---

## Success Criteria

### Code Quality

- ✅ 90%+ test coverage
- ✅ 100% type hint coverage
- ✅ Zero mypy errors
- ✅ Zero lint errors
- ✅ <20KB bundle size

### Documentation Quality

- ✅ Comprehensive README
- ✅ API documentation complete
- ✅ Integration guide complete
- ✅ Migration guide complete
- ✅ Examples functional

### Security

- ✅ No token leakage in logs/errors
- ✅ Fail-secure error handling
- ✅ Constant-time comparisons
- ✅ Security headers by default

### Developer Experience

- ✅ Clear error messages
- ✅ Minimal boilerplate (factory functions)
- ✅ Type-safe APIs
- ✅ Flask-like familiarity

---

## Next Steps

1. **Review this implementation plan** - Approve architecture, API design, and approach
2. **Clarify any ambiguities** - Resolve open questions before implementation
3. **Begin Phase 1** - Set up repository structure
4. **Iterate** - Adjust plan as needed during implementation

**Ready to proceed?** Let me know if you'd like to discuss any aspect of the plan or if you're ready to start implementation.
