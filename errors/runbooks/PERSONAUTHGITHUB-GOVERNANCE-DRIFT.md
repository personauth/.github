# PERSONAUTHGITHUB-GOVERNANCE-DRIFT: Organization repository governance metadata drifted

## Error DSL

```log-error-dsl
{"category":"CONTRACT","causes":["Baseline `.governance/` or `docs/README.md` or `errors/README.md` missing or stale."],"code":"PERSONAUTHGITHUB-GOVERNANCE-DRIFT","doNot":["Do not bypass governance checks."],"meaning":"`wellman check` detected missing or outdated baseline metadata in `personauth/.github`.","owner":"service:personauth","relatedEventTypes":["validation_failed","error_raised"],"remediation":["Run `wellman adopt auto` and verify `wellman check` and `docs/check.py`."],"schema":"wellmanifest.logs/error/v1","severity":"ERROR","title":"Organization repository governance metadata drifted","verification":["Run `wellman check --root .` and confirm 0 errors."],"version":1}
```

## Situation

`wellman check` reported governance drift in `personauth/.github`.

## Meaning

`wellman check` detected missing or outdated baseline metadata in `personauth/.github`.

## Safe resolution

1. Run `wellman adopt auto` in a ticket worktree.
2. Refresh `.governance/docs.json`, `docs/README.md`, and `errors/`.

## Verification

- Run `wellman check --root .` and confirm 0 errors.

## Do not

- Do not bypass governance checks.

## Related events

`validation_failed`, `error_raised`
