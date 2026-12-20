## Developer tools & real-time systems

I build web services, real-time simulations, and tools for reviewing code changes. I also mentor developers in debugging and software design.

In a simulation, I can replay a bug by fixing the initial state, the random seed, and the timing of each input. In code review, I want the same thing — a way for another engineer to reproduce what I observed.

### Testing a fix against the original bug

When a pull request changes both the code and its tests, **would the new test have caught the original bug?**

I built [Change Proof](https://github.com/puffynNeroun/change-proof) to run each revision with its own tests, then run the selected new tests against the old implementation. It checks for the expected assertion failure and reports timeouts and import errors separately.

[Run the example](https://github.com/puffynNeroun/change-proof/tree/main/examples/quickstart) · [Sample report](https://github.com/puffynNeroun/change-proof/blob/main/examples/quickstart/sample-report.md) · [Verdict logic](https://github.com/puffynNeroun/change-proof/blob/main/src/core/evaluate-evidence.mjs)

### Handling a timeout after a merge request

GitHub can merge a pull request even if the client never receives a response. In [Rulden](https://github.com/ruldenhq/rulden), I worked on a recovery path that sends the merge request once, then checks GitHub for the result. If the CLI can’t verify the outcome, it stops and tells the operator what to inspect.

[Design rationale](https://github.com/ruldenhq/rulden/blob/main/docs/ENGINEERING_CASE_STUDY.md#retry-ownership-and-ambiguous-state-recovery) · [Recovery test](https://github.com/ruldenhq/rulden/blob/a8764e4e39b7eebc1664ec4e42612a6068af12c4/tools/forge-validator/test/merge-pr.test.mjs#L1305) · [Pull request](https://github.com/ruldenhq/rulden/pull/168)

---

**Tools** · `TypeScript` `Node.js` `Python` `PostgreSQL` `React` `GitHub Actions`
