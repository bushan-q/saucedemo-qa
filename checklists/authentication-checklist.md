# Authentication checklist

Date: 2026-12-15. Results reported by tester.
Default valid credentials: `standard_user` / `secret_sauce`. Exact inputs are only listed where recorded.

| ID | Check | Expected behavior | Result |
|---|---|---|---|
| CL-001 | Valid credentials | Catalog opens | Pass |
| CL-002 | Valid username, invalid password | Login denied; error shown | Pass |
| CL-003 | Invalid username, valid password | Login denied; error shown | Pass |
| CL-004 | Both credentials invalid | Login denied; error shown | Pass |
| CL-005 | Empty username | Username required error | Pass |
| CL-006 | Empty password | Password required error | Pass |
| CL-007 | Both fields empty | Username required error | Pass |
| CL-008 | Whitespace in username | Invalid username rejected | Pass |
| CL-009 | Whitespace in password | Invalid password rejected | Pass |
| CL-010 | Password masking | Password characters masked | Pass |
| CL-011 | Submit using Enter | Valid login submitted | Pass |
| CL-012 | Error display | Relevant error visible | Pass |
| CL-013 | Heading clickability | No documented click behavior | Observation |
| CL-014 | Username case sensitivity | Incorrect username case rejected | Pass |
| CL-015 | Password case sensitivity | Incorrect password case rejected | Pass |
| CL-016 | Long password | Invalid long password rejected without breaking UI | Pass |
| CL-017 | Login button | Valid credentials submitted | Pass |
| CL-018 | Dismiss error | Error message dismissed | Pass |
| CL-019 | Different test accounts | Valid profiles accepted; locked profile denied | Pass |
| CL-020 | Cross-browser behavior | Authentication behavior consistent across tested browsers | Pass (browser details unrecorded) |

## Execution limitations
Heading clickability has no documented requirement. Whitespace positions and long-password length were not recorded. Cross-browser coverage is not independently established.
Expected behavior is a test oracle for this practice project, not a supplied product specification. Exact invalid inputs and browser versions are not fully recorded. CL-020 remains a reported pass, not independently verified cross-browser coverage.
CL-019: standard_user, problem_user, performance_glitch_user, error_user and visual_user accepted; locked_out_user denied (tester-reported).
