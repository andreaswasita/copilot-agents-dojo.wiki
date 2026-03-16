# Multi-Stack Examples

The dojo is **stack-agnostic** — the Six Disciplines work regardless of language or framework. But code standards in `.github/copilot-instructions.md` need to be customized for your project.

This page provides detailed examples for each supported fighting style.

---

## How to Use

1. Open `.github/copilot-instructions.md` in your repo
2. **Keep the sections for your stack** — delete the rest
3. **Customize** for your specific project conventions
4. The behavioral governance (disciplines, skills, task management) stays the same across all stacks

---

## TypeScript 📘

### Code Standards

```markdown
### TypeScript
- Always use TypeScript with `strict: true`
- Naming: camelCase for variables/functions, PascalCase for components/types
- Styling: Tailwind CSS + shadcn/ui components
- Testing: Write Vitest tests for every new component/logic
- Architecture: Next.js App Router, Server Actions, React Server Components when possible
- Security: Never commit secrets, use environment variables
- Imports: Use path aliases (`@/components/`, `@/lib/`)
- Error handling: typed error boundaries, never swallow errors
```

### Test Example

```typescript
// tests/auth/login.test.ts
import { describe, it, expect, vi } from 'vitest';
import { handleLogin } from '@/lib/auth/login';

describe('handleLogin', () => {
  it('returns user data on valid credentials', async () => {
    const result = await handleLogin({
      email: 'user@example.com',
      password: 'valid-password',
    });
    expect(result.user.email).toBe('user@example.com');
    expect(result.token).toBeDefined();
  });

  it('throws AuthError on invalid credentials', async () => {
    await expect(
      handleLogin({ email: 'user@example.com', password: 'wrong' })
    ).rejects.toThrow('Invalid credentials');
  });

  it('rate limits after 5 failed attempts', async () => {
    for (let i = 0; i < 5; i++) {
      await handleLogin({ email: 'user@example.com', password: 'wrong' })
        .catch(() => {});
    }
    await expect(
      handleLogin({ email: 'user@example.com', password: 'wrong' })
    ).rejects.toThrow('Too many attempts');
  });
});
```

### Common Tooling

| Tool | Purpose | Command |
|------|---------|---------|
| Vitest | Testing | `npx vitest` |
| TypeScript | Type checking | `npx tsc --noEmit` |
| ESLint | Linting | `npx eslint .` |
| Prettier | Formatting | `npx prettier --check .` |

---

## Python 🐍

### Code Standards

```markdown
### Python
- Type hints on all function signatures
- Formatting: Black (line length 88)
- Testing: pytest with fixtures, aim for >80% coverage
- Linting: ruff or flake8
- Architecture: FastAPI or Django conventions as applicable
- Dependency management: pyproject.toml / requirements.txt pinned
- Error handling: explicit exceptions, no bare `except:`
- Imports: absolute imports, isort for ordering
```

### Test Example

```python
# tests/test_auth.py
import pytest
from httpx import AsyncClient
from app.main import app
from app.models.user import User


@pytest.fixture
async def client():
    async with AsyncClient(app=app, base_url="http://test") as ac:
        yield ac


@pytest.fixture
async def test_user(db_session):
    user = User(email="test@example.com", hashed_password="$2b$12$...")
    db_session.add(user)
    await db_session.commit()
    return user


class TestLogin:
    async def test_login_success(self, client: AsyncClient, test_user: User):
        response = await client.post("/auth/login", json={
            "email": "test@example.com",
            "password": "valid-password",
        })
        assert response.status_code == 200
        assert "access_token" in response.json()

    async def test_login_invalid_credentials(self, client: AsyncClient):
        response = await client.post("/auth/login", json={
            "email": "nonexistent@example.com",
            "password": "wrong",
        })
        assert response.status_code == 401

    async def test_login_missing_fields(self, client: AsyncClient):
        response = await client.post("/auth/login", json={})
        assert response.status_code == 422
```

### Common Tooling

| Tool | Purpose | Command |
|------|---------|---------|
| pytest | Testing | `pytest -v` |
| Black | Formatting | `black .` |
| ruff | Linting | `ruff check .` |
| mypy | Type checking | `mypy .` |
| coverage | Coverage | `pytest --cov=app` |

---

## Java ☕

### Code Standards

```markdown
### Java
- Follow Google Java Style Guide
- Testing: JUnit 5 + Mockito for unit tests
- Build: Maven or Gradle (match existing project)
- Architecture: Spring Boot patterns, constructor injection
- Security: OWASP dependency check in CI
- Error handling: custom exception hierarchy, @ControllerAdvice for API errors
- Logging: SLF4J with structured logging
```

### Test Example

```java
// src/test/java/com/example/auth/AuthServiceTest.java
package com.example.auth;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AuthServiceTest {

    @Mock
    private UserRepository userRepository;

    @Mock
    private PasswordEncoder passwordEncoder;

    @InjectMocks
    private AuthService authService;

    @Test
    @DisplayName("Login with valid credentials returns JWT token")
    void loginSuccess() {
        var user = new User("user@example.com", "$2a$10$hash");
        when(userRepository.findByEmail("user@example.com"))
            .thenReturn(Optional.of(user));
        when(passwordEncoder.matches("password", "$2a$10$hash"))
            .thenReturn(true);

        var result = authService.login("user@example.com", "password");

        assertThat(result.getToken()).isNotBlank();
        assertThat(result.getUser().getEmail()).isEqualTo("user@example.com");
    }

    @Test
    @DisplayName("Login with wrong password throws AuthException")
    void loginFailsWithWrongPassword() {
        var user = new User("user@example.com", "$2a$10$hash");
        when(userRepository.findByEmail("user@example.com"))
            .thenReturn(Optional.of(user));
        when(passwordEncoder.matches("wrong", "$2a$10$hash"))
            .thenReturn(false);

        assertThatThrownBy(() -> authService.login("user@example.com", "wrong"))
            .isInstanceOf(AuthenticationException.class)
            .hasMessage("Invalid credentials");
    }
}
```

### Common Tooling

| Tool | Purpose | Command |
|------|---------|---------|
| JUnit 5 | Testing | `mvn test` / `gradle test` |
| Mockito | Mocking | (included via test dependencies) |
| SpotBugs | Static analysis | `mvn spotbugs:check` |
| OWASP Dependency-Check | CVE scanning | `mvn dependency-check:check` |

---

## Go 🐹

### Code Standards

```markdown
### Go
- Follow standard library conventions and `go fmt`
- Testing: table-driven tests with `testing` package
- Error handling: explicit, no panic in library code
- Architecture: clean package boundaries, interfaces for testability
- Naming: short variable names in tight scope, descriptive for exports
- Imports: stdlib first, then external, then internal
```

### Test Example

```go
// auth/auth_test.go
package auth_test

import (
    "testing"

    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"

    "yourproject/auth"
)

func TestLogin(t *testing.T) {
    tests := []struct {
        name      string
        email     string
        password  string
        wantErr   bool
        errMsg    string
    }{
        {
            name:     "valid credentials",
            email:    "user@example.com",
            password: "correct-password",
            wantErr:  false,
        },
        {
            name:     "wrong password",
            email:    "user@example.com",
            password: "wrong",
            wantErr:  true,
            errMsg:   "invalid credentials",
        },
        {
            name:     "nonexistent user",
            email:    "nobody@example.com",
            password: "password",
            wantErr:  true,
            errMsg:   "user not found",
        },
        {
            name:     "empty email",
            email:    "",
            password: "password",
            wantErr:  true,
            errMsg:   "email required",
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            svc := auth.NewService(mockUserRepo(t))
            result, err := svc.Login(tt.email, tt.password)

            if tt.wantErr {
                require.Error(t, err)
                assert.Contains(t, err.Error(), tt.errMsg)
                return
            }

            require.NoError(t, err)
            assert.NotEmpty(t, result.Token)
        })
    }
}
```

### Common Tooling

| Tool | Purpose | Command |
|------|---------|---------|
| go test | Testing | `go test ./...` |
| go vet | Static analysis | `go vet ./...` |
| golangci-lint | Linting | `golangci-lint run` |
| go fmt | Formatting | `go fmt ./...` |

---

## .NET 🛡️

### Code Standards

```markdown
### .NET
- Nullable reference types enabled
- Testing: xUnit + FluentAssertions
- Architecture: clean architecture, MediatR for CQRS if applicable
- Security: never log PII, use IOptions pattern for config
- Error handling: Result pattern or custom exceptions, global exception handler
- Naming: PascalCase for public, _camelCase for private fields
```

### Test Example

```csharp
// tests/Auth.Tests/AuthServiceTests.cs
using FluentAssertions;
using Moq;
using Xunit;

namespace Auth.Tests;

public class AuthServiceTests
{
    private readonly Mock<IUserRepository> _userRepo = new();
    private readonly Mock<IPasswordHasher> _hasher = new();
    private readonly AuthService _sut;

    public AuthServiceTests()
    {
        _sut = new AuthService(_userRepo.Object, _hasher.Object);
    }

    [Fact]
    public async Task Login_WithValidCredentials_ReturnsToken()
    {
        // Arrange
        var user = new User("user@example.com", "$2a$10$hash");
        _userRepo.Setup(r => r.FindByEmailAsync("user@example.com"))
            .ReturnsAsync(user);
        _hasher.Setup(h => h.Verify("password", "$2a$10$hash"))
            .Returns(true);

        // Act
        var result = await _sut.LoginAsync("user@example.com", "password");

        // Assert
        result.Token.Should().NotBeNullOrEmpty();
        result.User.Email.Should().Be("user@example.com");
    }

    [Fact]
    public async Task Login_WithInvalidPassword_ThrowsAuthException()
    {
        // Arrange
        var user = new User("user@example.com", "$2a$10$hash");
        _userRepo.Setup(r => r.FindByEmailAsync("user@example.com"))
            .ReturnsAsync(user);
        _hasher.Setup(h => h.Verify("wrong", "$2a$10$hash"))
            .Returns(false);

        // Act
        var act = () => _sut.LoginAsync("user@example.com", "wrong");

        // Assert
        await act.Should().ThrowAsync<AuthenticationException>()
            .WithMessage("Invalid credentials");
    }

    [Theory]
    [InlineData("", "password")]
    [InlineData("user@example.com", "")]
    [InlineData(null, "password")]
    public async Task Login_WithMissingFields_ThrowsValidationException(
        string? email, string password)
    {
        var act = () => _sut.LoginAsync(email!, password);

        await act.Should().ThrowAsync<ValidationException>();
    }
}
```

### Common Tooling

| Tool | Purpose | Command |
|------|---------|---------|
| xUnit | Testing | `dotnet test` |
| FluentAssertions | Assertions | (NuGet package) |
| dotnet format | Formatting | `dotnet format` |
| SonarAnalyzer | Static analysis | (NuGet analyzer) |

---

## Customizing for Your Stack

### Monorepo with Multiple Languages

If your project uses multiple languages:

```markdown
## Code Standards

### Frontend (TypeScript)
[TypeScript standards here]

### Backend (Python)
[Python standards here]

### Infrastructure (Go)
[Go standards here]
```

### Adding a New Language

To add standards for a language not listed here (Rust, Ruby, Kotlin, Swift, etc.):

1. Follow the same structure: standards, test example, tooling table
2. Add it to `.github/copilot-instructions.md` under Code Standards
3. Submit a PR to the dojo repo to share with the community

See **[Contributing](Contributing)** for guidelines.
