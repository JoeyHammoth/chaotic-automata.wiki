# Architecture

**Status: proposal.** The design document's architecture sections (4–7) are absent from the file; this
page is the working sketch until they are written. It is subordinate to the decision records in
`docs/adr/`.

## Three layers, one truth

```text
pipeline (Python)            data products              site (TypeScript)
rules, metrics, sweeps  ──►  *.bin, tile pyramid  ──►  atlas · inspector ·
bootstrap CIs, embeddings     (versioned)              hashlife · stress lab
        ▲                                                    │
        └────────────── engines (Rust → WASM) ◄───────────────┘
                        shared by both sides
```

## Layers

**Engines.** Discrete simulation in Rust compiled to WebAssembly, with a TypeScript CPU fallback for
environments without WASM. Continuous rules (Lenia-lite) run on WebGPU with a CPU fallback. Every
engine has an independent reference implementation (ADR 0002).

**Pipeline.** Python owns the offline sweep, metrics, uncertainty estimates and the embedding job. It
writes immutable data products plus the golden files that pin them.

**Site.** TypeScript owns interaction, rendering and export. It reads published classifications rather
than computing them, and simulates only for live views.

## Data products

| Artefact | Contents | Approx. size |
|---|---|---|
| `lifelike_metrics.bin` | 512×512×~16 metrics, fp16 | ~8 MB |
| `lifelike_classes.bin` | per-pixel labels + agreement score | <1 MB |
| `lifelike_embed2d.bin` | 2D layout coordinates, fp16 | ~1 MB |
| `lifelike_embed_vec.bin` | compact vectors | 8–33 MB |
| `tiles/{z}/{x}/{y}.webp` | colouring pyramid | tens of MB |

Rollout thumbnails are not shipped: they are simulated on demand in milliseconds.

## The URL is the state

Rule, seed, metric, zoom and open instrument all live in the query string. That is why export is a
link plus a version hash rather than a screenshot, and why a figure can be reproduced later.

## Runtime tiers

| Tier | Provides | Fallback |
|---|---|---|
| WebGPU | Lenia-lite, large-grid stepping, overlays | WASM |
| WASM | discrete rules, HashLife, deciders | TypeScript CPU |
| CPU | correctness floor, slower | — |

A tier changes speed, never output. Deterministic rules must agree bit-for-bit across tiers; if they
do not, that is a bug.

## Deployment

GitHub Pages, built and published by CI from `main`. No server, no secrets, no analytics.

## Open questions

- Engine stack: **Rust → WASM, bit-packed**, chosen by measurement (ADR 0004). TypeScript `u8` is the
  reference floor, not the fast path. The full sweep is 6 minutes at 64² and about 7 hours at 512².
- Whether the atlas ships one colouring per load or streams extra metric layers.
- How embeddings fit the page-weight budget: quantisation or subsample.
- Site framework: the atlas is canvas-first, so a framework may buy little.
