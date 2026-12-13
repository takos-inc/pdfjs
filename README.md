# PDF.js Viewer for Takosumi / Takoform Edge

A standards-based browser PDF viewer and annotation tool built from Mozilla PDF.js, supporting local PDF files, text search, highlighting, drawing, and form filling.

This repository is a Takosumi-packaged fork of [mozilla/pdf.js](https://github.com/mozilla/pdf.js) by Mozilla Foundation, licensed under the **Apache-2.0** license.

## Deployment Architecture (Static-Only `WorkerVersion`)

This package deploys PDF.js Viewer to [Takosumi](https://takosumi.com) / Takoform Edge using a **true static-only `WorkerVersion`** (`handlers = []`, `run_worker_first = false`, zero Worker code bundles, zero WfP scripts):

- Built directly from upstream source into `deploy/takoform-edge-v1/artifacts/assets/`.
- Pinned via an immutable SHA-256 `StaticAssetBundle/1.0.0` manifest (`deploy/takoform-edge-v1/artifacts/assets-manifest.json`).
- OpenTofu module in `deploy/takoform-edge-v1/` targeting `registry.opentofu.org/takos-inc/edge` (`~> 1.0`).
- Runs 100% client-side in your browser — no backend server or external storage required.

## Upstream & License

- **Upstream repository**: https://github.com/mozilla/pdf.js
- **Upstream author / copyright**: Mozilla Foundation
- **License**: Apache-2.0 (see upstream license file in this repository)
