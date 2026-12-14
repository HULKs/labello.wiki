# Contributing to Labello

Use the [architecture](https://github.com/HULKs/labello/wiki/Architecture) to locate the behavior's owner and
read the affected [current documentation](https://github.com/HULKs/labello/wiki/Home) before editing. Code and
tests define current behavior; plans and historical records stay in
[docs/archive](https://github.com/HULKs/labello/blob/main/docs/archive/README.md).

## Set up and verify

`rustup show` installs the pinned Rust compiler, rustfmt and Clippy. The web client needs
the Node.js version in `apps/labello-web/.nvmrc`.

Run from the repository root:

```sh
./scripts/verify.sh changed origin/main
```

The script selects documentation checks, the locked Rust baseline and the web client
checks for the changed paths. For a change confined to the web client and
documentation, it leaves the broad browser suites to the hosted `Testing` check
([local browser runs](https://github.com/HULKs/labello/wiki/Verification#local-browser-runs)). An unclassified path,
unavailable required check, or stale lockfile fails verification. Use a recorded
comparison-base SHA for stacked work. The [verification guide](https://github.com/HULKs/labello/wiki/Verification)
defines exact commands and additional risk-specific checks.

## Make a change

1. Inspect status/diffs and preserve unrelated work. Trace the complete production
   flow, callers, failure boundaries, and platform adapters.
2. Implement the narrowest complete change at its shared owner. Add a focused
   regression test for nontrivial behavior and update its current documentation.
3. Run canonical verification and applicable manual checks. Check web changes on the
   real route in Chromium.
4. Fill the PR template with requirements, evidence, commands/results, omissions,
   risks, and preserved unrelated changes. Visual changes require reviewer-accessible
   screenshots or recordings when opening the draft.
5. Publish a verified draft as Awaiting CI when publication is requested. Only
   exact-current-head success of the required `Testing` check permits an authorized
   Ready for review handoff. Independent review can proceed alongside CI.
   [Review gates](https://github.com/HULKs/labello/wiki/Verification#artifact-safety-and-review-gates)
   define when the verdict counts toward acceptance.

The requested endpoint determines whether the task also owns CI fixes, assignments,
and project transitions. Follow [workflow scope](https://github.com/HULKs/labello/wiki/Verification#workflow-scope).
Preserve existing reviewer requests. Merging, closing issues, and marking accepted
require user authorization, passing CI, and independent review. Before coordinating
several issues or testing stacked PRs together, read [parallel development](https://github.com/HULKs/labello/wiki/Parallel-development).

## Edit documentation

Edit current Markdown in this repository; the wiki is generated from those files.
Run `python3 scripts/docs.py check` for links, anchors, metadata, and publication
coverage. Keep proposals and delivery records under `docs/archive/`; the publisher
rejects archive entries. See [documentation and wiki](https://github.com/HULKs/labello/wiki/Documentation-and-wiki) for the page
list, local preview, and publishing procedure. Use Git history in place of document
owner, status, date, or commit headers.
