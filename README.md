# regis-backstage-demo

Demo target repository for the [Regis Backstage plugins](https://github.com/trivoallan/regis-backstage).

This repo hosts a **published Regis report index** and the per-image
`report.json` files it points to. It exists so the **image-onboarding (intake)
flow** has a real repository to open pull requests against: the
`regis-image-onboarding` scaffolder template builds a single index fragment,
then `publish:github:pull-request` opens a PR adding it here.

## Layout

| Path | What it is |
| --- | --- |
| `regis-index.d/index.json` | The index header: schema version and the catalog of playbooks. |
| `regis-index.d/images/<slug>.json` | One fragment per onboarded image (identity, digest, tier, score, owner, `reportUrl`). |
| `reports/<name>.json` | The per-image Regis `report.json` each fragment's `reportUrl` resolves to. |

The Regis backend entity provider reads `regis-index.d/` (point
`regis.catalog.indexDirUrl` at it) and mints catalog `Resource` entities from
the fragments. Each fragment's `reportUrl` is served over HTTP from this repo's
`reports/` directory via `raw.githubusercontent.com`.

## How intake wires in

1. A user runs the **Request image onboarding** template in Backstage and
   selects this repo as the index repository.
2. The `regis:index:add-entry` action writes
   `regis-index.d/images/<slug>.json` into the scaffolder workspace.
3. `publish:github:pull-request` opens a PR adding that fragment here.
4. CI scans the image and the policy gate decides admission (Slice C); merging
   the PR publishes the image into the portfolio.

`tier` / `score` / `digest` are filled by the CI scan — an intake PR adds only
the identity-level fields needed to keep the entry schema-valid.

## Serving the reports

Because this repo is public, the reports are reachable without a token at:

```
https://raw.githubusercontent.com/trivoallan/regis-backstage-demo/main/reports/<name>.json
```

which is exactly what the fragment `reportUrl` fields point to.

---

This data is generated from the demo dataset in the main repo
(`examples/regis-dataset.cjs`). Don't hand-edit it — regenerate at the source.
