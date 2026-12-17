# authz-matrix

Declarative authorization testing for APIs: describe **who may do what to whose objects** in one YAML matrix, and get generated tests for **BOLA** (Broken Object Level Authorization) and **BFLA** (Broken Function Level Authorization).

> Status: 🟡 scaffolding. Target apps: [OWASP crAPI](https://github.com/OWASP/crAPI) first, then [OWASP Juice Shop](https://github.com/juice-shop/juice-shop).

## Why

Access control is the most common class of API vulnerability, and the number of role × endpoint × owner combinations grows too fast to check by hand. That is a test-generation problem, so it can be solved the way SDETs solve test matrices: parametrize it, run it in CI, and keep it as a regression suite.

## How it will work

```yaml
# matrix.yaml (draft)
roles: [anonymous, user_a, user_b, admin]
endpoints:
  - name: get_vehicle_location
    method: GET
    path: /identity/api/v2/vehicle/{vehicle_id}/location
    owner_param: vehicle_id
    allow: [owner, admin]
```

1. Fixtures log in as two regular users plus an admin and create objects owned by each.
2. The generator expands the matrix into pytest cases: every role × endpoint × object owner.
3. A test is **red** if a role gets access that the matrix forbids, and **green** after the fix.
4. A report shows the matrix as a heatmap of expected vs. actual access.

## Roadmap

- [ ] crAPI in docker-compose, two-user fixtures
- [ ] Matrix schema and pytest generator
- [ ] MVP on crAPI with a CI badge
- [ ] Juice Shop support and heatmap report
- [ ] Write-up: "From a BOLA finding to a regression test"

## References

- [OWASP API Security Top 10: API1 BOLA, API5 BFLA](https://owasp.org/API-Security/)
- [OWASP WSTG: Testing for BOLA](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/12-API_Testing/02-API_Broken_Object_Level_Authorization)

## Responsible use

Run only against applications you own or are explicitly allowed to test, such as the local intentionally vulnerable labs above.
