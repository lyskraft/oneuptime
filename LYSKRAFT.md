# Lyskraft build of OneUptime

This fork carries a small set of patches on top of an upstream OneUptime release, for Lyskraft's self-hosted
OneUptime. Upstream: https://github.com/OneUptime/oneuptime (Apache-2.0 outside `ee/`; no `ee/` file is changed here).

## Branches

- `lyskraft/18.0.0`: upstream tag `18.0.0` (77cba27) plus the patches below. This is what runs in production
  and the fork's default branch.
- `main`: mirror of upstream `main`. Not built or deployed.
- Feature branches: cut from `lyskraft/18.0.0`, merged into it by pull request.

## Rules

- Patches change logic and prompts only. No database schema changes, so moving to a newer upstream release is a
  rebase, not a migration.
- One concern per commit, written so it can also be offered upstream as a pull request.
- Upstream's workflows are removed on `lyskraft/**` branches. The only workflow is
  `.github/workflows/lyskraft-app-image.yml`.

## Image

Every push to a `lyskraft/**` branch builds the App image (community edition, linux/amd64) and pushes
`ghcr.io/lyskraft/oneuptime-app:<upstream version>-lk.<run number>`. The app and worker containers both run it.
Rolling back is pointing `compose.yaml` back at `oneuptime/app:<upstream version>`.

## Moving to a newer upstream release

1. Create `lyskraft/<new version>` from the upstream tag.
2. Cherry-pick the patch commits from the current `lyskraft/*` branch; drop any upstream has fixed.
3. Remove upstream's workflows again and keep `lyskraft-app-image.yml`.
4. Build, test on staging, then switch the image.

## Patches

| Commit subject | Files | Why |
|---|---|---|
| ci: build the app image for Lyskraft | `.github/workflows/` | Our own image build; upstream's release workflows removed on this branch. |
