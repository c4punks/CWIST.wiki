# Contributing

The full guide is
[CONTRIBUTING.md](https://github.com/c4punks/CWIST/blob/dev/CONTRIBUTING.md).
The essentials:

## Workflow

```sh
git clone --recursive https://github.com/c4punks/CWIST.git
cd CWIST
git checkout -b your-branch origin/dev
# ... change, build, test ...
```

* Branch from `dev` and open pull requests against `dev`, never `main`
  ([Branches and Releases](Branches-and-Releases)).
* Run the tests that cover your change; `make test` runs everything, and
  `make SANITIZE=address,undefined test` is worth running for anything that
  touches memory or concurrency. `make tutorials-check` when you change a
  public API.
* Commit messages follow `type(scope): short description`
  (`fix(http2): ...`, `docs(gc): ...`, `chore(deps): ...`).
* Reference the issue your change addresses.

## Writing rules

For issues, pull requests, commit messages and documentation:

* **Plain ASCII.** No em dashes (use ` - ` or restructure), no smart quotes,
  arrows or ellipsis characters; write `RFC 6455 section 5.4`.
* **Match the artifact.** An issue describes the problem (observed behavior,
  reproduction, expectation). A PR describes the change, how it was verified
  (commands, measured numbers) and what it deliberately does not do. A doc
  describes the code as it exists in the tree it ships with.
* **No speculation as fact.** Results must come from a run anyone can repeat.
  Label hypotheses as such. "c=512, wrk t4, 3 runs, p99.999 went from
  60.4 ms to 26.2 ms" is a PR sentence; "this should improve tail latency" is
  not.

## Code conventions

* Allocate with `cwist_alloc()` / `cwist_free()`. CI's raw-allocator gate
  (`cwist audit --gate`) fails on new bare `malloc`/`free` calls under `src/`
  unless they are reviewed into `scripts/ci/malloc-baseline.txt`.
* Every `static inline` helper in a public header needs an `_extern`
  out-of-line version or a listed reason in
  `scripts/ci/check_inline_exports.py`, so bindings can call it.
* Public functions carry Doxygen comments; the generated reference is at
  <https://c4punks.github.io/CWIST/>.

## Documentation

Documentation lives in `docs/` in the repository. Wiki pages marked
"Source:" are generated from those files, so fix the file, not the wiki page.
The other wiki pages are maintained here.

## Security reports

Open an issue titled `[CVE/<component>]` with the affected code, a
reproduction and a suggested fix, or reach the maintainers on
[Discord](https://discord.gg/6F8HDmNAPg).
