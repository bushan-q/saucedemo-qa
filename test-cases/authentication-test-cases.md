# Authentication test cases

Environment: macOS Tahoe 26.5.2; Apple M1; Chrome 158.0.8127.89 (tester-reported).

## TC-001 — Successful login

**Priority:** High  
**Preconditions:** Logged out.

1. Open https://www.saucedemo.com/.
2. Enter username `standard_user` and password `secret_sauce`.
3. Click Login.

- Expected: Authentication succeeds; catalog opens
- Actual: Authentication succeeded; redirect not separately recorded
- Result: PASS (tester-reported)
- Executed: 2026-12-15 12:03 KST

## TC-002 — Invalid password

**Priority:** High  
**Preconditions:** Logged out.

1. Open https://www.saucedemo.com/.
2. Enter username `standard_user` and password `notvalid`.
3. Click Login.

- Expected: Login denied; error displayed
- Actual: Login denied; error displayed
- Result: PASS (tester-reported)
- Executed: 2026-12-15 12:10 KST

## TC-003 — Empty credentials

**Priority:** High  
**Preconditions:** Logged out.

1. Open https://www.saucedemo.com/.
2. Leave both username and password fields empty.
3. Click Login.

- Expected: Username required error
- Actual: Epic sadface: Username is required
- Result: PASS (tester-reported)
- Executed: 2026-12-15 12:14 KST

## TC-004 — Locked account

**Priority:** High  
**Preconditions:** Logged out.

1. Open https://www.saucedemo.com/.
2. Enter username `locked_out_user` and password `secret_sauce`.
3. Click Login.

- Expected: Locked account error
- Actual: Epic sadface: Sorry, this user has been locked out.
- Result: PASS (tester-reported)
- Executed: 2026-12-15 12:14 KST

## TC-005 — Login using Enter

**Priority:** Low  
**Preconditions:** Logged out.

1. Open https://www.saucedemo.com/.
2. Enter username `standard_user` and password `secret_sauce`.
3. Press Enter.

- Expected: Authentication succeeds; catalog opens
- Actual: Authenticated and redirected to catalog
- Result: PASS (tester-reported)
- Executed: 2026-12-15 12:24 KST

TC-001: catalog redirect was not separately recorded; the original reported status is retained.
