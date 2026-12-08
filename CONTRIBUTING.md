# Contributing

Open pull requests against **`develop`**, not `main`. `main` is what projects install, and it takes changes only
through a release, which merges `develop` into it. A pull request against `main` from any other branch fails the
`Pull request base` check; change its base with **Edit** next to the title, or `gh pr edit <number> --base develop`.

Before you push, run `script/check`, or install the pre-push hook with `prek install`, which runs it for you. Use a prek
installed for your user (`uv tool install prek`), not one from a project's virtualenv: the hook records its path. The
rules for writing a skill are in [`AGENTS.md`](AGENTS.md).
