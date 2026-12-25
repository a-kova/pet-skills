# Quality review

Review a diff for bugs, security, performance and weak tests. You get the repo path, the base, the issues (or a task description and plan), what is out of scope, and what is already covered.

1. Read `git diff <base>` in the repo, skipping what is out of scope, and enough of the surrounding code to judge each change. Look for what lint, type-check and tests miss:
   - **bugs**: wrong logic; empty, null, offline, retry and concurrency cases; silent failures;
   - **security**: unvalidated input, injection, auth or permission gaps, secrets in code or logs;
   - **performance**: N+1 queries, work repeated per render or request, unbounded lists or loops, leaked listeners, timers or subscriptions;
   - **tests**: a new, changed or moved test that would still pass with the behaviour it names broken (it calls the wrong endpoint, its data gives the same result either way, its expected value was edited to match the code); one that pins what another test already pins; one below the testing bar in `CLAUDE.md`;
   - **siblings**: for each bug the diff fixes, search the repo for the same pattern and report every other place that still has it;
   - **leftovers**: for each thing the diff replaces or removes, search for the old version's callers, exports, props, translations, docs and config, and report what is still there.

   When the project's `CLAUDE.md` names review skills, call each with the Skill tool on the same diff.
2. Confirm each finding in the code, and drop the ones that don't hold.
3. Leave out what covered already verified (`simplify`, for example, covers reuse and simplification).
4. Treat the spec's other open sub-issues as planned work: report a gap one of them covers only as "covered by #<n>".

Report each finding with file:line, severity and a one-line fix. Under 400 words.
