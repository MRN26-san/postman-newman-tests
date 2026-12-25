# Postman API Tests with Newman and GitHub Actions

API test automation practice project. The tests run in Postman, from the command line with Newman, and automatically in GitHub Actions on every push.

## What is tested

The **Auth tests** folder checks the login flow of a demo API (DummyJSON):

| Test | Expected result |
|---|---|
| Login with valid credentials | 200 OK, access token returned and saved |
| Get profile using the saved token | 200 OK, correct user returned |
| Login with a wrong password | 400, "Invalid credentials", no token |
| Call the profile API with a fake token | 401, "Invalid/Expired Token", no user data |

Total: 4 requests, 11 assertions.

## Concepts used

- Positive and negative API test cases
- Bearer token authorization
- Request chaining (token saved in an environment variable)
- Assertions on status code, message and response body
- Environment file for variables
- Newman (command line runner)
- CI with GitHub Actions

## Files

- `My Collection.postman_collection.json`: the Postman collection
- `Demo.postman_environment.json`: environment variables
- `.github/workflows/newman.yml`: CI workflow

## How to run locally

```
npm install -g newman
newman run "My Collection.postman_collection.json" -e "Demo.postman_environment.json" --folder "Auth tests"
```

## CI

The workflow in `.github/workflows/newman.yml` runs on every push to `main`. It installs Node.js and Newman, then runs the Auth tests folder. Results are visible in the **Actions** tab.

## Note

This project uses a public demo API with dummy data. No real credentials are stored here.
