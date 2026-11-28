
# Login Page Test Cases

## Project: Login Page Testing

| TC ID | Test Scenario | Test Data | Expected Result | Status |
|---|---|---|---|---|
| TC01 | Login with valid credentials | Valid username and password | User should login successfully | Not Executed |
| TC02 | Login with invalid username | Wrong username | Error message should appear | Not Executed |
| TC03 | Login with invalid password | Wrong password | Error message should appear | Not Executed |
| TC04 | Login with both fields empty | Blank fields | Validation message should appear | Not Executed |
| TC05 | Login with empty username | Blank username | Username required message | Not Executed |
| TC06 | Login with empty password | Blank password | Password required message | Not Executed |
| TC07 | Verify password masking | Enter password | Password should be hidden | Not Executed |
| TC08 | Verify Forgot Password | Click Forgot Password | Password reset option should appear | Not Executed |
| TC09 | Verify Login button | Click Login | Login action should execute | Not Executed |
| TC10 | Verify logout | Click Logout | User should logout successfully | Not Executed |
| TC11 | Verify username field | Enter valid username | Username should be accepted | Not Executed |
| TC12 | Verify password field | Enter valid password | Password should be accepted | Not Executed |
| TC13 | Verify error message | Enter invalid credentials | Correct error should appear | Not Executed |
| TC14 | Verify password case sensitivity | Enter incorrect letter case | Login should be rejected | Not Executed |
| TC15 | Verify username spaces | Enter spaces only | Validation should appear | Not Executed |
| TC16 | Verify special characters | Enter special characters | Input should be handled correctly | Not Executed |
| TC17 | Verify browser refresh | Refresh login page | Login page should load correctly | Not Executed |
| TC18 | Verify Enter key | Press Enter after credentials | Login action should execute | Not Executed |
| TC19 | Verify session after logout | Press browser back after logout | Protected page should not be accessible without authentication | Not Executed |
| TC20 | Verify multiple invalid attempts | Enter wrong password repeatedly | Account security behavior should be verified | Not Executed |
