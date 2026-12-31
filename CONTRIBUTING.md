# Contributing

These rules apply to all contributors, with or without AI tools.

## Workflow

1. Search the open issues for duplicates.
2. Open an issue before you write code. This also applies to small bug fixes.
3. Make a branch for the issue. Do not push to the default branch.
4. Commit the code, the tests and the docs on the branch.
5. Open a pull request (PR) to the default branch.
6. A maintainer approves and merges the PR.

## Issues

The issue is the only planning record. Do not add planning files to the repository.

Write a title that says what is wrong or what changes. Do not write "Improve X".

For a **bug**, include:

- **Context:** the version or commit, and the setup.
- **Bug:** what happens, what the user sees, and the cause (`path:line`) if you know it.
- **Repro:** the exact steps and the real output.
- **Fix:** the proposed fix, if you have one. Name the alternatives that you rejected and why.

For a **change**, include the sections that apply:

- **Problem:** who is affected and what they cannot do.
- **Proposal:** numbered points. Mark a breaking change **BREAKING**.
- **Expected behavior:** observable behavior only (inputs, outputs, errors, limits).
  - **Requirement:** one sentence with SHALL or MUST. One behavior for each requirement.
  - **Scenario:** `WHEN` or `GIVEN` a condition, `THEN` the result. Each requirement has at least one. Include the error case.
- **Out of scope:** what you reject and why.
- **Decisions:** each choice, the alternatives that you rejected and the reason.
- **Risks and trade-offs:** `[Risk] → Mitigation`.
- **Impact:** code areas, config keys, APIs, dependencies and migration.
- **Open questions:** only questions that cannot change the proposal. If one depends on another issue, write `Depends on #N`.

Leave out a section that has nothing to say. Track progress with a checklist in the issue, not in a file.

## Pull requests

- Link each PR to its issue in the description.
  - Use `Closes #N` if the PR completes the issue.
  - Use `Refs #N` if the PR is only related to the issue.
- If the PR departs from the issue, update the issue.
- If the PR changes behavior, update the docs in the same PR.
- Do not close an issue by hand when a PR resolves it. The merge closes it.

## Commit messages

- Subject: imperative, present tense, 72 characters maximum, no final period.
- Body: say what changed and why.

## Writing

Write issues, PRs, commits, comments and docs in simple technical English:

- Use short sentences with one idea each.
- Use the active voice.
- Use one name for one thing.

## Security

Do not put secrets, tokens or private data in code, commits, issues or PRs.
