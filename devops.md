# DevOps: Docker, GitHub Actions, and dev containers

[Back to the field guide](README.md) · [Docker CLI](https://docs.docker.com/reference/cli/docker/) · [GitHub Actions for Node.js](https://docs.github.com/en/actions/how-tos/writing-workflows/building-and-testing/building-and-testing-nodejs) · [VS Code Dev Containers](https://code.visualstudio.com/docs/devcontainers/create-dev-container)

**Use the right tool:** Docker runs an app and its dependencies. CI checks changes in a clean environment. A dev container gives contributors a consistent workspace. None of these, by itself, deploys a production release.

## 1. Docker commands

An **image** is a packaged template. A **container** is an instance of that image. A **named volume** persists independently of the container.

| Action | Command |
| --- | --- |
| Build from a Dockerfile in the current directory | `docker build -t signup-app:local .` |
| Run a web app and bind its port to this machine | `docker run --rm --name signup-app -p 127.0.0.1:3000:3000 signup-app:local` |
| See running and stopped containers | `docker ps -a` |
| Follow logs / open a shell | `docker logs -f signup-app` / `docker exec -it signup-app sh` |
| Stop the container | `docker stop signup-app` |
| Validate a Compose configuration | `docker compose config --quiet` |
| Build and start app dependencies | `docker compose up -d --build` |
| See service health / follow database logs | `docker compose ps` / `docker compose logs -f db` |
| Open a database shell in a Compose service | `docker compose exec db psql -U signup -d signup` |
| Stop and remove Compose containers | `docker compose down` |

The web server inside its container must listen on `0.0.0.0` for published ports to reach it. For an app and Postgres both in Compose, the hostname is normally the service name, e.g. `db:5432`. If you run the app directly on your laptop, use `localhost` and the database’s **published host port**, not necessarily 5432.

**Common mistake:** `docker compose down -v` also removes Compose-managed named volumes and attached anonymous volumes. That can delete your local Postgres data. Normal `down` leaves named volumes alone. Add a `.dockerignore` for `node_modules`, build output, Git metadata, and local secret files such as `.env.local`.

## 2. GitHub Actions: CI for a Node app

Copy this into the **app repo** as `.github/workflows/ci.yml`, not this docs-only repo. Commit `package-lock.json` and define the npm scripts shown below. For Vitest, a typical test script is `"test": "vitest run"` so CI exits instead of waiting in watch mode.

~~~yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  checks:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '24'
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test
      - run: npm run build
~~~

- **Triggers:** PRs targeting `main` and pushes to `main`. `npm ci` fails if the lockfile and package manifest disagree. The cache speeds downloads; it doesn’t replace installation.
- **Nested app:** set `defaults.run.working-directory` to the app folder, and set `cache-dependency-path` on setup-node to that folder’s `package-lock.json`. The run default does not apply to `uses:` steps.
- **Database tests:** use an isolated test database, for example a PostgreSQL service with a health check. Run migrations before the tests; never point CI at production. For a job running directly on the runner, publish the service port and connect to `localhost`; inside a job container, use the service name.
- **Protect main:** once the workflow runs successfully, choose its actual check name under required status checks. Keep production deploys and secrets separate from PR checks. For stricter supply-chain control, pin third-party actions to reviewed full commit SHAs.

~~~mermaid
flowchart LR
    P["PR to main or push to main"] --> I["Checkout + Node + npm ci"]
    I --> L["Lint and types"]
    L --> T["Tests"]
    T --> B["Build"]
    B --> G["CI check passes"]
~~~

If CI fails, open **Actions → run → failed step** and reproduce that exact command with the same Node version. Don’t rerun a deterministic failure without changing something.

## 3. VS Code Dev Containers

Install Docker and the VS Code **Dev Containers** extension. In the app repo, add `.devcontainer/devcontainer.json`:

~~~json
{
  "name": "Signup App",
  "image": "mcr.microsoft.com/devcontainers/typescript-node:1-24-bookworm",
  "remoteUser": "node",
  "forwardPorts": [3000],
  "postCreateCommand": "npm ci",
  "customizations": {
    "vscode": {
      "extensions": ["dbaeumer.vscode-eslint"]
    }
  }
}
~~~

1. Open the app folder in VS Code and run **Dev Containers: Reopen in Container** from the Command Palette.
2. In the VS Code terminal, confirm `node --version` and run `npm run dev`. Open the forwarded port in **Ports**. Use **Dev Containers: Rebuild Container** after changing image or environment configuration.
3. If the app also needs Postgres, use a Compose-backed dev container: set `dockerComposeFile`, `service`, and `workspaceFolder` in place of `image`, and add a database service with a named volume. Set the DB host to that service name.

In a fresh dev container, `postCreateCommand` runs after creation, not every terminal session. For a nested app, change the install command to run in its folder. Review a repo’s dev-container configuration before opening it: lifecycle commands run automatically. Keep secrets out of the committed config and image.
