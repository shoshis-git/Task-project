# Manual Test Cases – Task Flow

Manual testing of the login and team-creation screens.

**Environment:** [chrome], [windows]
**Result:** 10 test cases – 7 passed, 3 failed

## Test cases

| # | Screen | Test case | Steps | Expected result | Status |
|---|---|---|---|---|---|
| 1 | Login | Valid login | Enter an existing email and the correct password, click "Login" | User enters the system | Pass |
| 2 | Login | Wrong password | Enter an existing email and a wrong password, click "Login" | Error message, no access | Pass |
| 3 | Login | Access without login | While logged out, enter an internal URL (`/teams`) and press Enter | Redirect to the login screen | Pass |
| 4 | Login | Empty password | Fill in the email only | Login button is disabled | Pass |
| 5 | Teams | Create a team | Enter a team name, click "Create team" | Team appears on the screen with a success message | Pass |
| 6 | Teams | Empty team name | Leave the name empty, click "Create team" | Error message, no team created | Pass |
| 7 | Teams | Spaces-only team name | Enter only spaces, click "Create team" | Error message, no team created | Pass |
| 8 | Teams | Duplicate team name | Enter the name of an existing team, click "Create team" | Error message, no team created | **Fail** (Issue 1) |
| 9 | Teams | Very long team name | Enter a name of 200 characters, click "Create team" | Error message, no team created | **Fail** (Issue 2) |
| 10 | Teams | Double click on "Create team" | Enter a new name, quickly click "Create team" twice | Only one team is created | **Fail** (Issue 3) |Pass after fix (Issue 3)

## Issues found

There was no written requirements document. Issues 1 and 2 are therefore also open product questions: should duplicate names be allowed, and what is the maximum name length?

### Issue 1 – Two teams can be created with the same name

**Precondition:** logged in; a team with the same name already exists

**Steps to reproduce:**
1. Enter the name of the existing team
2. Click "Create team"

**Expected:** error message, no team created
**Actual:** another team with the same name is created, with a success message

### Issue 2 – A very long team name is accepted

**Precondition:** logged in

**Steps to reproduce:**
1. Enter a team name of 200 characters
2. Click "Create team"

**Expected:** error message, no team created
**Actual:** the team is created, with a success message

### Issue 3 – Double click on "Create team" creates two teams

**Precondition:** logged in

**Steps to reproduce:**
1. Enter a new team name
2. Quickly click "Create team" twice

**Expected:** only one team is created
**Actual:** two teams with the same name are created
**Status:** fixed and retested 

**Result:** 10 test cases – first run: 7 passed, 3 failed. After fixing Issue 3 and retesting: 8 passed, 2 failed

