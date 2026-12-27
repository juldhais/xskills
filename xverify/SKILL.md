---
name: xverify
description: Verify the issues found by xreview by testing each one. Use when the user runs /xverify or asks to verify review findings.
---

# xverify
Prove or disprove each `/xreview` finding with a test, then ask which to fix. Do not fix anything before the user chooses.

1. Get the findings from the chat or what the user named. If there are none, stop and suggest `/xreview`.
2. Run `/xtest` with the findings as its scope, but do not fix the code when a test fails: here, a failure is the evidence.
3. For each finding, write a test that asserts the correct behaviour and run it. If an existing test already covers it, run that instead.
4. Set the result:
   - **Confirmed:** the test fails because of the reported problem, not a setup or test error.
   - **Not reproduced:** the test exercises the reported case and passes.
   - **Not testable:** a test cannot show it (for example dead code). Say why.
5. Keep the tests for confirmed findings. Remove the other tests you added.
6. Report each finding: result, `file:line`, test name, and the command and output that prove it. Never claim a result without running the test.
7. If any finding is confirmed, ask with AskUserQuestion which to fix, naming the findings in each option:
   - **Recommended:** the ones you judge worth fixing now, with a short reason
   - **High only:** high severity findings
   - **All:** every confirmed finding
   - **None:** stop here
8. Fix only what the user chose, then rerun the kept tests and the affected tests. Report what was fixed and which kept tests still fail.
9. Do not commit unless asked.
