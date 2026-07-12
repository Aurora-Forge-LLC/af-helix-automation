# af-helix-automation

Cross-app **end-to-end API automation** for the AF-Helix platform, authored with
[Bruno](https://www.usebruno.com/) (git-native, file-based). QA automation engineers
own this repo and work independently of the app teams.

## Scope — what lives here vs. in the app repos

| Tier | Where | Owner | Runs against |
|---|---|---|---|
| Unit + per-service integration | inside each app repo (`af-helix-ats`, `af-helix-engine`, …) | app devs | local Postgres, gates the app's PRs |
| **Cross-app E2E journeys** | **this repo** | **QA** | a **deployed** environment (DIT/SIT) |

Keep fast per-service tests in the app repos — this repo is only for journeys that
span services (they have no natural home in a single app repo). Useful accident of
the architecture: **every endpoint in these flows is served by the ATS** (the engine
is called server-side), so the collections only need one base URL, `{{baseUrlAts}}`.

## Layout

```
environments/        local.bru · dit.bru · sit.bru   (base URLs; secrets declared, not stored)
01-auth/             register → login → refresh → logout
02-submission/       login → create job order → create submission →
                     send-to-interview → get submission → poll dispatch audit
03-interview/        candidate exchange → candidate consent (uses the scoped link
                     token captured in 02-submission)
.github/workflows/   e2e.yml — run in CI, publish JUnit + HTML report
testkube/            testworkflow.yaml — run in-cluster; runs show up in the Testkube dashboard
```

Folders are number-prefixed so a full-collection run executes in dependency order
(auth → submission → interview); variables captured in one step (`accessToken`,
`submissionId`, `candidateLinkToken`, …) flow to the next within a single run.

## Run it

Prereqs: Node 20+. No global install needed — the Bruno CLI is a dev dependency.

```bash
npm ci

# Local (bare ATS). Secrets are passed at runtime, never committed:
npx bru run -r --env local \
  --env-var opEmail="qa.operator@helix.test" \
  --env-var opPassword="********" \
  --reporter-html results/report.html

# Or a single flow:
npx bru run -r 01-auth --env local
```

Open `results/report.html` for the run results. Prefer the desktop
[Bruno app](https://www.usebruno.com/downloads) for interactive authoring/debugging —
it opens this folder directly.

### Secrets & the pre-seeded operator

`opEmail` / `opPassword` are declared **secret** in each environment (values never
committed). Seed one QA operator per environment once; its org must have the
`{{trackCode}}` engine track available. In CI the password comes from the platform
secret store; the `01-auth` flow instead registers a throwaway org/user per run, so
it needs no seeded operator.

## Add a scenario

1. Create a folder (or add to one), e.g. `04-placement/`.
2. Add number-prefixed `.bru` requests; set `meta { seq: N }` for order.
3. Chain data with `vars:post-response { fooId: res.body.id }` → use `{{fooId}}` downstream.
4. Assert with an `assert { … }` block and/or a `tests { … }` block.
5. Commit — CI and Testkube pick it up automatically.

## Async legs (events)

Some outcomes are eventually-consistent (e.g. `notification.requested` → delivery →
`notification_dispatch_audit`). Model these as a **poll-until** step — see
`02-submission/poll-dispatch-audit.bru` for the pattern (bounded retry via
`bru.runRequest`). These need the relevant service (e.g. `af-helix-notification`)
running in the target environment.

## Results portal

`testkube/testworkflow.yaml` runs this suite in-cluster; every run — status, history,
logs, artifacts — appears in the **Testkube dashboard**, the platform's "all test
runs" portal. The GitHub Actions workflow is the alternative/adjunct runner (nightly,
manual, or post-deploy smoke via `repository_dispatch`).
