# Login System – Test Execution Report

## Project Information

- Application: SauceDemo
- Testing Type: Manual Testing
- Browser: Google Chrome
- Operating System: Windows 11
- Tester: Jeanesty Adraneda
- Test Execution Date: December 7, 2026

## Test Execution Summary

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-001 | Login with valid credentials | User successfully logs in | Successfully redirected to Products page | PASS |
| TC-002 | Login with invalid username | Error message should appear and login should be rejected | Epic sadface: Username and password do not match any user in this service | PASS |
| TC-004 | Login with empty username | Username required message should appear | Epic sadface: Username is required | PASS |
## Observations

### TC-001 – Valid Login
- The user successfully logged in.
- The application redirected to the Products page.
- Result: PASS

### TC-002 – Invalid Username
- Entered an invalid username: invalid_user
- Entered the password: secret_sauce
- The application rejected the login attempt.
- Displayed error: "Epic sadface: Username and password do not match any user in this service"
- Result: PASS

### TC-004 – Empty Username
- Left the username field empty.
- Entered the password: secret_sauce
- The application rejected the login attempt.
- Displayed error: "Epic sadface: Username is required"
- Result: PASS

## Overall Status

Testing is currently in progress.
