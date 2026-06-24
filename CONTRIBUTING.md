# Contributing to Captains Cloud

Thank you for contributing. These guidelines apply to every repository in the
[CPTNZ-Tech](https://github.com/CPTNZ-Tech) organization.

> The authoritative engineering methodology, architecture, and governance rules live in
> each repository's `CLAUDE.md` / `docs/`. Where this guide and that specification differ,
> the specification wins.

## Ground rules

- **Read before you edit.** Never modify a file you have not read in the current session.
- **One logical change per pull request.** Do not mix unrelated changes, and never mix
  formatting-only changes with logic changes.
- **No refactor while implementing a feature.** Keep them in separate PRs.
- **Never delete or skip tests to make them pass.** Fix the code, not the test.
- **No new dependency without justification.** List it in the PR description and explain why.
- **Never hardcode secrets.** Use environment variables; document new ones in `.env.example`.
- **No personal data on blockchain**, in logs, or in analytics events.

## Workflow

1. **Branch** from `main`: `feat/<short-name>`, `fix/<short-name>`, `docs/<short-name>`, `chore/<short-name>`.
2. **Plan** non-trivial work first: goal, files to touch, risks, verification steps, out-of-scope.
3. **Implement** in small, atomic commits.
4. **Verify** locally — run, in order: type-check / build → unit tests → affected suites → lint.
5. **Open a PR** using the template and fill in every section.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(scope): add reserved-fleet booking endpoint
fix(dispatch): respect captain passport level in scoring
docs(architecture): record ADR-0033
test(wallet): cover double-entry reversal
chore(ci): cache pnpm store
```

Types: `feat` · `fix` · `refactor` · `test` · `docs` · `chore` · `perf` · `ci` · `build`.

## Definition of done

- [ ] Build, tests, and lint pass — with real output shown in the PR.
- [ ] Every changed function that adds a path has a test exercising it.
- [ ] Documentation updated (module / API / events / ADR / release notes as relevant).
- [ ] Diff is minimal, atomic, and scoped.
- [ ] Schema / contract / API changes update all existing usages.

## Architecture decisions

Major decisions (framework, data model, open-source component, auth, ledger, deployment,
event architecture, smart-contract design, major refactor) require an **ADR** in
`docs/decisions/` before implementation.

## Security

Never open a public issue for a vulnerability. Follow [`SECURITY.md`](SECURITY.md).
