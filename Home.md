# Labello documentation

See the [product glossary](https://github.com/HULKs/labello/wiki/Product-glossary) for the names used in the interface.

Start with [getting started](https://github.com/HULKs/labello/wiki/Getting-started), then choose the guide for your
work. These pages describe the implemented application. Code and tests resolve
any disagreement with the prose.

## Use Labello

| Guide | Contents |
| --- | --- |
| [Getting started](https://github.com/HULKs/labello/wiki/Getting-started) | Local setup, first dataset, sign-in, connection troubleshooting |
| [Annotation and review](https://github.com/HULKs/labello/wiki/Annotation-and-review) | Boxes, skeletons, controls, corrections, navigation, drafts |
| [Stylus input](https://github.com/HULKs/labello/wiki/Stylus-input) | Pen controls, evidence, physical iPad procedure |
| [Dataset administration](https://github.com/HULKs/labello/wiki/Dataset-administration) | Schema reuse, roles, image ingestion, inspection, statistics, snapshots |
| [Model prelabels](https://github.com/HULKs/labello/wiki/Model-prelabels) | ONNX model supply, inference, selection, batch hints, reset and provenance |
| [Dataset import](https://github.com/HULKs/labello/wiki/Dataset-import) | Supported YOLO/COCO profiles, source upload, planning, coverage, publication |
| [Guided migration](https://github.com/HULKs/labello/wiki/Guided-migration) | Box-to-pose work, exclusions, discoveries, companion boxes |
| [Dataset export](https://github.com/HULKs/labello/wiki/Dataset-export) | Selection, completeness, artifacts, preservation and round trips |
| [Assignment](https://github.com/HULKs/labello/wiki/Assignment) | Eligibility, leases, completion, balance, previous review, correction transactions |
| [Contribution scoring](https://github.com/HULKs/labello/wiki/Contribution-scoring) | Rewards, deductions, daily tiers, focus workflows, leaderboard meaning |
| [Current limitations](https://github.com/HULKs/labello/wiki/Current-limitations) | Partial features, unsupported behavior, operating constraints |

## Operate a server

| Guide | Contents |
| --- | --- |
| [Configuration](https://github.com/HULKs/labello/wiki/Configuration) | Server settings, authentication, environment, resource limits |
| [Release and deployment](https://github.com/HULKs/labello/wiki/Release-and-deployment) | Release gates, cutover checklist, guest transaction, rollback |
| [Guest setup](https://github.com/HULKs/labello/wiki/Guest-setup) | Debian LXC provisioning, permissions, user services, Caddy |
| [Operations](https://github.com/HULKs/labello/wiki/Operations) | Logging, health, capacity, backup, restore, upgrades, incident handling |
| [Persistence and recovery](https://github.com/HULKs/labello/wiki/Persistence-and-recovery) | Artifact authority, event transactions, schema compatibility, recovery |
| [Event history](https://github.com/HULKs/labello/wiki/Event-history) | Workflow event replay, historical compatibility, server-owned commands |

## Develop Labello

| Guide | Contents |
| --- | --- |
| [Contributing](https://github.com/HULKs/labello/wiki/Contributing) | Setup and change/review workflow |
| [Architecture](https://github.com/HULKs/labello/wiki/Architecture) | Crates, dependency direction, shared interfaces |
| [Workflow policy](https://github.com/HULKs/labello/wiki/Workflow-policy) | Domain validation, API authorization, storage transaction boundaries |
| [HTTP API](https://github.com/HULKs/labello/wiki/HTTP-API) | Routes, access, wire types, limits, responses |
| [UI design](https://github.com/HULKs/labello/wiki/UI-design) | Layout, interaction, accessibility, viewport acceptance |
| [UI implementation](https://github.com/HULKs/labello/wiki/UI-implementation) | Web client owners and boundaries |
| [Web client](https://github.com/HULKs/labello/blob/main/apps/labello-web/README.md) | Stack, contracts, commands, scenarios, live tests |
| [Verification](https://github.com/HULKs/labello/wiki/Verification) | Canonical checks, risk profiles, CI, review gates |
| [Parallel development](https://github.com/HULKs/labello/wiki/Parallel-development) | Worktrees, dependent branches, combined verification |
| [Documentation and wiki](https://github.com/HULKs/labello/wiki/Documentation-and-wiki) | Editing, checking links, publication, archive boundary |

Update the relevant current page when behavior changes. Keep each detailed
contract in one place and link to it from user guides. Documents have no owner,
status, date, or revision headers; Git records their history.

Plans, proposals, target requirements, and delivery records belong in the
repository-only [archive](https://github.com/HULKs/labello/blob/main/docs/archive/README.md). They are preserved for context and
excluded from the wiki. Planned work is tracked in
[GitHub issues](https://github.com/HULKs/labello/issues).
