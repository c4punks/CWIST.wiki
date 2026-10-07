# Branches and Releases

## Branches

| Branch | Role |
|---|---|
| `dev` | Integration branch. Every pull request targets `dev`. |
| `main` | Release branch. It only receives reviewed commits cherry-picked from `dev` by a maintainer; releases and patch releases are tagged here. |

`main` and `dev` share no git history, so a pull request opened against `main`
cannot be retargeted; a CI workflow recreates such PRs against `dev`. A PR
that lands by cherry-pick shows as **Closed** (not Merged) and gets the
`merged-via-cherry-pick` label and a comment naming the commits.

This wiki describes `dev`.

## Differences between `dev` and the latest release

Known differences at the time of writing (release v3.9):

| Item | `dev` | v3.9 / `main` |
|---|---|---|
| WebTransport client (`cwist_http3_client_webtransport_connect()` and the `cwist_webtransport_client_*` functions) | present (lsquic pinned to the #629 API) | absent (lsquic pinned to upstream master) |
| `cwist_http3_last_close_error()` | present | absent |
| `CWIST_ENDPOINT_PUBLIC_FIXED` restricted public response cache (commit `ce9cde55`) | absent | present |

## Releases

* Tags: `vX.Y` for feature releases, `vX.Y.Z` for hotfixes only.
* Each release publishes `cwist-X.Y.tar.gz` with every submodule and the
  SQLite amalgamation included; the Homebrew tap
  ([c4punks/homebrew-cwist](https://github.com/c4punks/homebrew-cwist)) is
  re-pinned to it.
* A release is tagged only when every CI workflow passed on the commit and
  the source archive builds and tests cleanly without git metadata.
* A serious bug in a released version (crash or hang in the default
  configuration, data loss, a security vulnerability, a broken binary, a
  severe availability regression) gets an emergency patch from `main`.

Release notes: <https://github.com/c4punks/CWIST/releases>. Roadmap:
[ROADMAP.md](https://github.com/c4punks/CWIST/blob/dev/ROADMAP.md).
