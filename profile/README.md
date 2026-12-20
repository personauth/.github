## [personauth.com](https://personauth.com) — one sign-in for the Heyasa ecosystem

personauth is the identity provider of Heyasa: people sign in once with a one-time
e-mail code (no passwords), and every Heyasa site, CLI and agent trusts the same
identity instead of shipping its own login.

| Repository | Role |
| --- | --- |
| [php](https://github.com/personauth/php) | Shared PHP library: e-mail one-time codes, sessions, OAuth 2.1 provider with PKCE S256, RFC 8628 device login, userinfo/revoke, relying-party `Client` with audience binding, SMTP |
| [personauth-com](https://github.com/personauth/personauth-com) | `personauth.com`, `api.personauth.com` (OpenAPI 3.1), `set.personauth.com`, and `admin.personauth.com` on Plesk: login, consent, device approval, discovery (RFC 8414), portal & UriBus catalogs |
| [docs](https://github.com/personauth/docs) | [docs.personauth.com](https://docs.personauth.com): OIDC and device-grant reference, PHP/JavaScript/Python client guides, limits (MkDocs Material) & CQRS user manual |
| [python](https://github.com/personauth/python) | Official stdlib-only Python client (`personauth` 0.1.0, Python 3.11+): OIDC + PKCE, RFC 8628 device grant, local portal registry and `personauth` CLI |
| [subauth](https://github.com/personauth/subauth) | Service-token and mapped-identity verification boundary for Subactor services |

**How projects sign in**

- **Websites** (lockerless.com, then oqllm and tellmesh) are OAuth 2.1 clients:
  authorization code + PKCE, then `/oauth/userinfo`.
- **CLIs and agents** use device login (RFC 8628): `lockerless login` shows a code,
  you approve it at personauth.com/device.
- **Services** use their own scoped tokens; personauth never stores their secrets —
  secrets live in [lockerless](https://github.com/lockerless).

```
lockerless.com ─┐                                        ┌── personauth/php
oqllm ──────────┼─ OAuth 2.1 + PKCE / device ──> personauth.com ──┼── personauth/python
tellmesh ───────┘  (OpenAPI 3.1: api.personauth.com)     └── docs.personauth.com
```

Standards: [wellmanifest/new-project](https://github.com/wellmanifest/new-project),
[wellmanifest/auth-lifecycle](https://github.com/wellmanifest/auth-lifecycle),
[wellmanifest/sso](https://github.com/wellmanifest/sso),
[wellmanifest/nl-api-llm](https://github.com/wellmanifest/nl-api-llm),
[wellmanifest/docs](https://github.com/wellmanifest/docs),
[wellmanifest/logs](https://github.com/wellmanifest/logs),
[wellmanifest/plesk](https://github.com/wellmanifest/plesk),
[wellmanifest/usermanual](https://github.com/wellmanifest/usermanual).
