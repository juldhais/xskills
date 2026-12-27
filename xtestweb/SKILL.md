---
name: xtestweb
description: Test a web feature in a real browser against a throwaway mock backend. Use when the user runs /xtestweb or asks to test, run or verify a web feature in the browser.
---

# xtestweb
Verify a web feature in a real browser. Never start the real backend.

1. Find the dev command, API URL setting and login flow in the docs and project files. Ask if unclear.
2. Read the feature's UI code, API client and backend contract so the mock matches the real API.
3. Write a dependency-free mock server in the scratchpad directory, never in the repo:
   - Free port, CORS headers, `OPTIONS` handling
   - Login as a user with the needed permissions
   - The feature's routes and lookups; empty `[]` or `{}` for the rest
   - Every request logged to a file
4. Install missing dependencies. Run the mock and dev server in the background. Point the app at the mock with an environment variable or flag; do not edit config or `.env*` files.
5. Open the app with `preview_start` and log in with made-up values. Prefer `find`, `read_page` and `get_page_text` over screenshots.
6. Test list and filters, create (invalid, then valid), edit, delete with confirm, permissions, and state after navigating away. After each write, check the logged request body against the contract.
7. Fix real bugs in the app code and retest.
8. Stop the mock and dev server (kill by port).
9. Report what passed, failed and was not tested. Do not commit unless asked.
