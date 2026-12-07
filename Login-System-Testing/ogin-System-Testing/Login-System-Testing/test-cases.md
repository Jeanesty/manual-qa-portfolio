# Login System – Test Cases

**Application:** SauceDemo  
**Testing Type:** Manual Testing  
**Module:** Login

| Test Case ID | Test Scenario | Test Steps | Test Data | Expected Result |
|---|---|---|---|---|
| TC-001 | Login with valid credentials | Enter username and password, then click Login | standard_user / secret_sauce | User should successfully log in |
| TC-002 | Login with invalid username | Enter an incorrect username and valid password | invalid_user / secret_sauce | Error message should appear |
| TC-003 | Login with invalid password | Enter valid username and incorrect password | standard_user / wrong_password | Error message should appear |
| TC-004 | Login with empty username | Leave username empty, enter password, then click Login | Empty / secret_sauce | Validation message should appear |
| TC-005 | Login with empty password | Enter username, leave password empty, then click Login | standard_user / Empty | Validation message should appear |
| TC-006 | Login with both fields empty | Leave both fields empty and click Login | Empty / Empty | Validation message should appear |
| TC-007 | Login with locked account | Enter locked account credentials | locked_out_user / secret_sauce | Account restriction message should appear |
| TC-008 | Verify password masking | Enter a password in the password field | secret_sauce | Password should appear masked |
