# Multi-tenant API authorization demo

This Python 3.12 demo uses SQLite and the standard library. It checks project ownership and role permissions at the WSGI entry point. Tests inject a synthetic authenticated actor through a trusted WSGI environment value. The demo has no login implementation or public server entry point.

Run from the repository root:

```sh
python -W error -m unittest discover -s research/api-authorization-demo -v
```

The tests cover all 12 role/action combinations, persisted state, missing authentication, and invalid input. See the [research note](../multi-tenant-api-authorization-review.md).

## What the regression tests verify

When an editor attempts to rename a project in another organization, the test checks that the API denies the request. It then reads the project from SQLite and verifies that its name is unchanged. The same permission matrix checks 12 role/action combinations across two fictional organizations. Checking persisted state catches cases where a request returns a denial after already modifying the record.

## References

- [OWASP Authorization Regression Testing Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Regression_Testing_Cheat_Sheet.html) for organizing authorization regression tests around a permission matrix.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) for validating permissions on every request.
