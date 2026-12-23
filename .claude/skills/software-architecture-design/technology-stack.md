# Technology Stack & Standards

This document records established technology choices and standards. It is loaded at the start of every software design task to ensure design options and decisions are grounded in existing institutional knowledge.

**Last reviewed:** 2026-12-23

**Usage:** These are the defaults. Use them unless an iteration explicitly explores alternatives and documents a rationale for deviation. Do not re-evaluate a standard technology without a specific driver to do so.

---

## Backend

| Concern | Standard | Notes |
|---------|----------|-------|
| Frameworks | **.NET 10, ASP.NET Core 10** | Aim for current LTS release |
| Languages | **C#**, **Typescript** | |
| ORM / Data access | **Entity Framework** | Code-first migrations; per-feature DbContext or shared DbContext depending on architecture style |
| Database | **Azure SQL, Microsoft SQL Server** | |

---

## Frontend

| Concern | Standard | Notes |
|---------|----------|-------|
| Framework | **React 18 + TypeScript** | SPA; feature modules aligned to backend slices |
| SPA authentication | **OAuth 2.0 Authorization Code + PKCE** | Access tokens held in memory only — never `localStorage` |
| API communication | **HTTPS REST** | Bearer token `Authorization` header on all requests |

---

## Authentication & Identity

| Concern | Standard | Notes |
|---------|----------|-------|
| Auth protocol | **OAuth 2.0 / OIDC** | Authorization Code + PKCE for SPAs; JWT Bearer for API-to-API |

---

## Cross-Cutting Concerns (Defaults)

| Concern | Standard | Notes |
|---------|----------|-------|
| Logging | Structured logging via standardised library | |
| Audit trail | Immutable audit log entries per data modification (who, what, when, field-level changes) | Required for all systems handling PHI |
| Secrets management | Environment-specific configuration; secrets not committed to source control | |
| TLS | TLS 1.2+ enforced in transit between all components | Required for all PHI data flows |

---