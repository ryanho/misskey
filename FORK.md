# ryanho/misskey fork

`ryan/main` = the latest upstream stable release tag (currently `2026.12.1`) + the commits below. The list is the git log itself:

```sh
git log --oneline 2026.12.1..ryan/main
```

## Commit prefixes

- `[upstream]` sent (or to be sent) as a PR to misskey-dev/misskey. Dropped once merged upstream.
- `[fork]` kept only in this fork, never sent upstream.

## Updating from upstream

```sh
git fetch upstream tag 2026.12.1   # the new release tag
git switch ryan/main
git rebase 2026.12.1               # commits already merged upstream are skipped automatically
git push --force-with-lease origin ryan/main
```

## Version number

The root `package.json` version is `<upstream version>-mistyreverie.<n>`, for example `2026.12.1-mistyreverie.1`. It is what nodeinfo, the About page and the server log show. `packages/misskey-js/package.json` keeps the plain upstream version.

- After a rebase where upstream bumped its version, `package.json` conflicts. Take upstream's new version, add `-mistyreverie.1`, then `git add package.json && git rebase --continue`.
- Fork versions only exist for upstream stable releases (`2026.12.1-mistyreverie.1`, never a beta). Rebase onto the release tag, not `upstream/develop`.
- When releasing fork-only changes on the same upstream version, raise `<n>` (`-mistyreverie.2`, ...).
- Rebuild (`pnpm build`) after changing it, since the version is baked in at build time.

Upstream PRs are opened from their own branch (for example `fix/mention-suggest-order`) based on `upstream/develop`, then cherry-picked onto `ryan/main` with the `[upstream]` prefix.

## Docker image

`.github/workflows/fork-docker.yml` builds the image (linux/amd64), starts it once as a check, and publishes it to `ghcr.io/ryanho/misskey` as `<version>` and `latest`. It runs when a tag equal to the `package.json` version is pushed:

```sh
git tag 2026.12.1-mistyreverie.1 ryan/main
git push origin 2026.12.1-mistyreverie.1
```
