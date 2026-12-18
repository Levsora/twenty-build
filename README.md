# Levsora Twenty build preflight

A manual, build-only check that the
[Levsora/twenty](https://github.com/Levsora/twenty) production container image can be
built on a standard GitHub-hosted Linux runner.

## What it does

`.github/workflows/levsora-image-preflight.yml`:

1. **Checks the inputs.** The source commit must be a full SHA on `Levsora/twenty` `main`,
   and `APP_VERSION` must be valid semver.
2. **Checks out that one commit** of the public `Levsora/twenty` repository, shallow and
   read-only.
3. **Builds the unmodified production Dockerfile target `twenty`** for `linux/amd64`. The
   image stays in the runner's temporary build store, and the runner is discarded after the
   job.
4. **Samples free disk every 15 seconds** and reports the minimum.
5. **Copies out the Lingui translation catalogs** built for the server, emails and frontend,
   and compares them with the committed catalogs.

The results appear in the run's job summary.

## What it does not do

- It uses no cloud credentials, no OIDC token, no repository secrets and no deployment
  environment.
- It doesn't log in to any registry, push an image or deploy anything.
- It runs only when started by hand from `main` (`workflow_dispatch`). Pushes and pull
  requests never trigger it.

## Inputs

| Input | Default |
|---|---|
| `source_sha` | `90fa92607ca912543ac1f1968c311fee78e82c98` |
| `app_version` | `2.75.0-levsora.45+90fa926` |

## Notes

- **Logs and summaries are public**, because this is a public repository. The job handles
  only public source code.
- **Disk sufficiency is not known in advance.** That is what this run measures. GitHub lists
  the standard public Linux x64 runner as 4 CPU, 16 GB RAM and 14 GB SSD.
- **Third-party actions are pinned to full commit SHAs.**
