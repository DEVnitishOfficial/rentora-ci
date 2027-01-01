# rentora-ci

Shared GitHub workflows, so every repo runs the same checks.

| Workflow | Checks |
|---|---|
| `go-ci.yaml` | Tests, lint, known vulnerabilities |
| `security.yaml` | Leaked secrets, CodeQL |
| `image.yaml` | Builds the Docker image and scans it with Trivy |

New service: copy everything in [templates/service](templates/service), including hidden files, into the new repo.

Actions and images are pinned to an exact version. Dependabot proposes updates to the actions weekly; images named inside a workflow are updated by hand.

GitHub settings to turn on: [docs/github-setup.md](docs/github-setup.md)
