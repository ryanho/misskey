# ryanho/misskey fork

`ryan/main` = upstream `develop` + the commits below. The list is the git log itself:

```sh
git fetch upstream
git log --oneline upstream/develop..ryan/main
```

## Commit prefixes

- `[upstream]` sent (or to be sent) as a PR to misskey-dev/misskey. Dropped once merged upstream.
- `[fork]` kept only in this fork, never sent upstream.

## Updating from upstream

```sh
git fetch upstream
git switch ryan/main
git rebase upstream/develop   # commits already merged upstream are skipped automatically
git push --force-with-lease origin ryan/main
```

Upstream PRs are opened from their own branch (for example `fix/mention-suggest-order`) based on `upstream/develop`, then cherry-picked onto `ryan/main` with the `[upstream]` prefix.
