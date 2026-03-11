## ADDED Requirements

### Requirement: Dev Auth Bypass
The system SHALL support a development-only authentication bypass mode that allows developers to access authenticated pages without logging in.

When `NODE_ENV === "development"` AND `SKIP_AUTH === "true"`, the `getSession` function MUST return a mock session object instead of calling the real auth API.

The mock session SHALL include:
- A static user object with `id`, `name`, `email`, `emailVerified`, `onboardingComplete: true`
- A static session object with valid structure matching the `better-auth` session shape
- All fields required by existing layouts and pages

The bypass MUST NOT activate in production (`NODE_ENV !== "development"`).

#### Scenario: Bypass activated via environment variable
- **WHEN** `SKIP_AUTH=true` is set in `.env.local` and the app runs in development mode
- **THEN** `getSession()` returns a mock session without contacting the auth server
- **THEN** all authenticated layouts render successfully without redirecting to `/login`

#### Scenario: Bypass not activated by default
- **WHEN** `SKIP_AUTH` is not set or is set to any value other than `"true"`
- **THEN** `getSession()` follows the normal authentication flow

#### Scenario: Bypass never activates in production
- **WHEN** `NODE_ENV !== "development"` regardless of `SKIP_AUTH` value
- **THEN** `getSession()` always calls the real auth API

#### Scenario: Onboarding skipped in bypass mode
- **WHEN** bypass is active
- **THEN** mock user has `onboardingComplete: true`, preventing redirect to `/onboarding`
