# PDF.js Viewer for Takosumi / Takoform Edge

A standards-based browser PDF viewer and annotation tool built from Mozilla PDF.js, supporting local PDF files, text search, highlighting, drawing, and form filling.

This repository is a Takosumi-packaged fork of [mozilla/pdf.js](https://github.com/mozilla/pdf.js) by Mozilla Foundation, licensed under the **Apache-2.0** license.

## Deployment Architecture (Static Assets)

The recommended Takoform Edge v2 module deploys PDF.js Viewer to [Takosumi](https://takosumi.com) with static assets and no Worker code:

- Built from the complete `generic-legacy` viewer output (without source maps), which includes the browser polyfills needed by supported Chromium versions.
- Pinned by `deploy/takoform-edge-v2/artifacts/assets-manifest.json`; unchanged assets retain their v1 immutable URLs.
- OpenTofu module in `deploy/takoform-edge-v2/` requires OpenTofu `>= 1.11.0` and `registry.opentofu.org/takos-inc/edge` `~> 2.0`.
- Runs 100% client-side in your browser — no backend server or external storage required.

The `deploy/takoform-edge-v1/` module and its `StaticAssetBundle/1.0.0` manifest remain available for existing installations. It uses a static-only `WorkerVersion` (`handlers = []`, `run_worker_first = false`).

## Upstream & License

- **Upstream repository**: https://github.com/mozilla/pdf.js
- **Upstream author / copyright**: Mozilla Foundation
- **License**: Apache-2.0 (see upstream license file in this repository)
