# Contributing to Teiride

Thank you for helping build Teiride. The same flow applies to every repository.

## The flow

1. **Start from an issue.** Every piece of work is an issue on the organisation's project board,
   with a type, a milestone and an owner. Found something new on the way? Open an issue for it.
2. **Branch from `main`:** `<type>/<issue>-<short-slug>`, for example `feat/42-ride-summary` or
   `fix/57-login-crash`.
3. **Commit in small steps** with [Conventional Commits](https://www.conventionalcommits.org):
   `feat(scope): add the ride summary`. Commits are signed. No AI or tool attribution in commits,
   branch names or pull requests.
4. **Run the repository's checks** before you push (see its own `CONTRIBUTING.md`).
5. **Open a pull request** that says `Closes #<issue>`, describes the change, shows screenshots for
   anything visible, and lists the checks you ran.
6. **Review and merge.** A maintainer reviews every pull request. Pull requests are squash-merged, so
   the title must be a Conventional Commit; the branch is deleted afterwards.

## Quality

- One way to do each thing, written once, in the layer it belongs to.
- Every state is designed: loading, empty, error, offline.
- Platforms stay identical in design and behaviour.
- No secrets, keys or personal data in code, issues or pull requests.

Each repository's own `CONTRIBUTING.md` adds its setup, commands and checks.
