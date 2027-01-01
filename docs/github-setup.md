# GitHub setup

Workflows alone do not block a bad merge. These settings do. Do this once per repo.

1. Push `rentora-ci` first. The other repos use its workflows.
2. Settings -> Rules: protect `main`. Require a pull request and passing checks, and block force pushes.
3. Settings -> Code security: turn on secret scanning with push protection, and Dependabot alerts.
4. Leave CodeQL "default setup" **off**. `security.yaml` already runs it, and the two conflict.
5. Settings -> Actions: set the default token permission to read only.
6. Install the CodeRabbit app from its website and select the Rentora repos.

If a repo is private, other repos cannot use its workflows until you allow it in Settings -> Actions. CodeQL on a private repo generally needs a paid plan, so `security.yaml` skips it there.
