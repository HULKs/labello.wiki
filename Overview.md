# Labello

<img src="https://raw.githubusercontent.com/HULKs/labello/main/apps/labello-web/src/lib/assets/favicon.svg" alt="Labello icon" width="96" />

Labello is a browser-based image annotation system for bounding boxes and
poses. It combines a Svelte web client with a Rust API and stores images,
annotations, reviews, and audit history on the filesystem.

> **Release status:** this tree is the rewrite candidate. It has not been deployed, and
> its [release gates](https://github.com/HULKs/labello/wiki/Release-and-deployment#release-gates) are open. Production still runs
> the previous client.

[Documentation](https://github.com/HULKs/labello/wiki/Home) · [GitHub Wiki](https://github.com/HULKs/labello/wiki) ·
[Contributing](https://github.com/HULKs/labello/wiki/Contributing) · [Issues](https://github.com/HULKs/labello/issues)

## What it does

- Annotate boxes and poses with undo, personal shortcuts, saved drafts and prepared
  predictions.
- Review each object and the full image. Reviewers can correct geometry or add missing
  objects.
- Browse datasets without reserving work, and return completed work to review with an
  audited reason.
- Manage classes, workflows, pose templates, instructions, roles and images. Copy an
  existing schema into a new dataset.
- Import explicit YOLO/COCO ground-truth profiles into new datasets. Export complete
  detection or pose datasets with documented [round-trip guarantees](https://github.com/HULKs/labello/wiki/Dataset-export).
- Convert boxes into poses through guided migration, with recorded exclusions.
- Track dataset completion, contributor activity, scores and streaks. Download
  snapshots and keep replayable event history.

## Run locally

Install [Rustup](https://rustup.rs/) and the Node.js version in
[`.nvmrc`](https://github.com/HULKs/labello/blob/main/apps/labello-web/.nvmrc). From the checkout, start the API:

```sh
cargo run --locked -p labello-server
```

The first start creates `labello.server.toml` and listens on `127.0.0.1:8080`.
In another terminal, start the web client:

```sh
cd apps/labello-web
npm ci
npm run dev
```

Open <http://127.0.0.1:8081> and sign in as the local administrator. Local admin login
is for loopback development only.

See [getting started](https://github.com/HULKs/labello/wiki/Getting-started) for the first dataset, login,
sign-in, and troubleshooting. For a hosted installation, use the
[configuration](https://github.com/HULKs/labello/wiki/Configuration), [deployment](https://github.com/HULKs/labello/wiki/Release-and-deployment), and
[operations](https://github.com/HULKs/labello/wiki/Operations) guides. The API does not serve the web client.

## Documentation

| Task | Guide |
| --- | --- |
| Label and review images | [Annotation and review](https://github.com/HULKs/labello/wiki/Annotation-and-review) |
| Configure datasets and inspect results | [Dataset administration](https://github.com/HULKs/labello/wiki/Dataset-administration) |
| Convert existing ground truth | [Import](https://github.com/HULKs/labello/wiki/Dataset-import), [guided migration](https://github.com/HULKs/labello/wiki/Guided-migration), [export](https://github.com/HULKs/labello/wiki/Dataset-export) |
| Understand work allocation and scores | [Assignment](https://github.com/HULKs/labello/wiki/Assignment), [scoring](https://github.com/HULKs/labello/wiki/Contribution-scoring) |
| Run and recover a server | [Configuration](https://github.com/HULKs/labello/wiki/Configuration), [operations](https://github.com/HULKs/labello/wiki/Operations), [persistence](https://github.com/HULKs/labello/wiki/Persistence-and-recovery) |
| Change the implementation | [Architecture](https://github.com/HULKs/labello/wiki/Architecture), [API](https://github.com/HULKs/labello/wiki/HTTP-API), [verification](https://github.com/HULKs/labello/wiki/Verification) |

The [documentation index](https://github.com/HULKs/labello/wiki/Home) covers the full suite. Current pages
are the source for GitHub Wiki. Plans, feature drafts, the target product
specification, and historical records are retained in [docs/archive](https://github.com/HULKs/labello/blob/main/docs/archive/README.md)
and excluded from wiki publication.

## Development

The Rust workspace separates domain policy, filesystem storage, HTTP handlers and the
server. The [web client](https://github.com/HULKs/labello/blob/main/apps/labello-web/README.md) has its own npm lockfile.

Run changed-path verification from the repository root:

```sh
./scripts/verify.sh changed origin/main
```

[Contributing](https://github.com/HULKs/labello/wiki/Contributing) describes the review workflow and
[verification](https://github.com/HULKs/labello/wiki/Verification) defines additional checks.

Overlapping bounding boxes of the same class are hidden within each image using
an administrator-configurable IoU threshold, default 0.9. Their records remain
in the dataset. See [configuration](https://github.com/HULKs/labello/wiki/Configuration) for winner selection,
migration behavior, and export preservation.

## Current limitations

Labello is under active development. These boundaries matter when choosing it:

- There is no offline annotation and no independent multi-annotator labeling.
- [Prelabels](https://github.com/HULKs/labello/wiki/Model-prelabels) support static YOLO detection and pose ONNX exports,
  supplied by the operator and run on Linux. External predictions cannot be imported.
- iPad with Apple Pencil, and screen readers, have no verified support claim yet.
- Import creates new datasets from the documented ground-truth profiles. It does not
  merge datasets or import segmentation, predictions, archives or remote sources.
- New datasets use schema v3. An operator upgrades datasets to v4 during maintenance.
  Pose template revisions, converting existing boxes and saved Not present draft
  answers need v4.
- Snapshots omit images, authentication, keybindings and private job state and cannot
  be restored by Labello. Back up the complete data root.
- One server process must own each data root. Large datasets need capacity validation.

See [all current limitations](https://github.com/HULKs/labello/wiki/Current-limitations) for operational, browser,
compatibility, and recovery details.
