# SmoothDeploy GitHub Action

Runs your Playwright tests on SmoothDeploy remote runners from a GitHub Actions job, with `mainsail test`. The step fails when the run fails. With the [SmoothDeploy GitHub App](https://github.com/apps/smoothdeploy-app) installed on the repository, the run also shows as a check on the commit and as a comment on the pull request ([setup guide](https://docs.smoothdeploy.com/github-app)).

## Usage

```yaml
jobs:
  smoothdeploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22
      - run: npm ci
      - id: smoothdeploy
        uses: smooth-deploy/mainsail-action@v1
        with:
          api-key: ${{ secrets.SMOOTHDEPLOY_API_KEY }}
      - if: always()
        run: echo "$RESULT $RUN_URL"
        env:
          RESULT: ${{ steps.smoothdeploy.outputs.result }}
          RUN_URL: ${{ steps.smoothdeploy.outputs.run-url }}
```

The CLI needs Node 22 or newer. Install your dependencies first: the CLI uses the `@playwright/test` installed in your project and uploads your `node_modules`. The action does not change your lockfile.

Create the API key in SmoothDeploy under **Operations → API keys** and store it as a repository or environment secret.

## Inputs

| Input | Required | Default | Meaning |
|---|---|---|---|
| `api-key` | yes | | Your SmoothDeploy API key |
| `working-directory` | no | `.` | Directory that holds `playwright.config.*`, relative to the workspace |
| `version` | no | `latest` | Version or dist-tag of `@smoothdeploy/mainsail` |
| `args` | no | empty | Extra `mainsail test` arguments, split on whitespace, for example `--project chromium --tunnel` |

## Outputs

| Output | Meaning |
|---|---|
| `run-url` | URL of the run on SmoothDeploy |
| `result` | Status of the run: `completed`, `failed` or `cancelled` |

Both outputs are written even when the run fails. They stay empty when the CLI printed no run, for example after a usage error.

## Exit codes

The step exits with the exit code of `mainsail test`: 0 passed, 1 tests failed, 2 could not run, 130 interrupted (for example when the job is cancelled).

## Documentation

[Run tests from the CLI](https://docs.smoothdeploy.com/getting-started/run-from-cli)
