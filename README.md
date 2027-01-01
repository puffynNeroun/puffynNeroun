### [Dreamshift](https://github.com/dreamshiftdev/dreamshift/pulls?q=is%3Apr+is%3Amerged+author%3ApuffynNeroun)

Two merged fixes in an open-source project, each with a test that fails on the old code. Search in the web, iOS and Android apps now finds Ukrainian words in either of two common spellings ([#9327](https://github.com/dreamshiftdev/dreamshift/pull/9327)). A step that an agent cancels no longer counts as running, so the next message reaches the agent ([#9339](https://github.com/dreamshiftdev/dreamshift/pull/9339)).

### [Change Proof](https://github.com/puffynNeroun/change-proof)

Checks whether a new regression test would have caught the original bug. Runs each revision with its own tests, then the selected new tests against the base implementation. Expects an assertion failure; timeouts and import errors are reported separately.

[Run the example](https://github.com/puffynNeroun/change-proof/tree/main/examples/quickstart) · [Sample report](https://github.com/puffynNeroun/change-proof/blob/main/examples/quickstart/sample-report.md) · [Verdict logic](https://github.com/puffynNeroun/change-proof/blob/main/src/core/evaluate-evidence.mjs)

### [Rulden](https://github.com/ruldenhq/rulden)

CLI for contract-driven pull request delivery. GitHub can merge a pull request even if the client never receives a response, so recovery is at-most-once: the merge request is sent once, then the result is reconciled against GitHub. If it cannot be verified, the CLI stops and tells the operator what to inspect.

[Design rationale](https://github.com/ruldenhq/rulden/blob/main/docs/ENGINEERING_CASE_STUDY.md#retry-ownership-and-ambiguous-state-recovery) · [Recovery test](https://github.com/ruldenhq/rulden/blob/a8764e4e39b7eebc1664ec4e42612a6068af12c4/tools/forge-validator/test/merge-pr.test.mjs#L1305) · [Pull request](https://github.com/ruldenhq/rulden/pull/168)

### [Last Stroke](https://laststrokeduel.pages.dev)

Browser sword duel. Every brush stroke in the fight is drawn by code at runtime, with no image files. Written with AI agents under my direction. [Trailer](https://youtu.be/zfxn2NPAc-Q)

---

`TypeScript` · `Node.js` · `Python` · `PostgreSQL` · `React` · `GitHub Actions`
