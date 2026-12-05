## [personauth.com](https://personauth.com) — one sign-in for the Heyasa ecosystem

personauth is the identity provider of Heyasa: people sign in once with a one-time
e-mail code (no passwords), and every Heyasa site, CLI and agent trusts the same
identity instead of shipping its own login.

| Repository | Role |
| --- | --- |
| [php](https://github.com/personauth/php) | Shared PHP library: e-mail one-time codes, sessions, OAuth 2.1 provider with PKCE S256, RFC 8628 device login, userinfo/revoke, relying-party `Client` with audience binding, SMTP |
| [personauth-com](https://github.com/personauth/personauth-com) | personauth.com portal on Plesk: login, consent, device approval, discovery (RFC 8414) |
| [docs](https://github.com/personauth/docs) | [docs.personauth.com](https://docs.personauth.com): OIDC and device-grant reference, PHP/JavaScript/Python client guides, limits (MkDocs Material) |
| [python](https://github.com/personauth/python) | Python surface for personauth identities (repository initialized; no implementation yet) |
| [subauth](https://github.com/personauth/subauth) | Service-token and mapped-identity verification boundary for Subactor services |

**How projects sign in**

- **Websites** (lockerless.com, then oqllm and tellmesh) are OAuth 2.1 clients:
  authorization code + PKCE, then `/oauth/userinfo`.
- **CLIs and agents** use device login (RFC 8628): `lockerless login` shows a code,
  you approve it at personauth.com/device.
- **Services** use their own scoped tokens; personauth never stores their secrets —
  secrets live in [lockerless](https://github.com/lockerless).

```
lockerless.com ─┐
oqllm ──────────┼─ OAuth 2.1 + PKCE / device login ──> personauth.com ── personauth/php
tellmesh ───────┘                                        (one library, no copies)
```

Standards: [wellmanifest/auth-lifecycle](https://github.com/wellmanifest/auth-lifecycle),
[wellmanifest/nl-api-llm](https://github.com/wellmanifest/nl-api-llm).
