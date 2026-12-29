# Quantum-Inspired Video Temporal Control (selected results)

**[Project page & video](https://chengadi.science/projects/qtcl-video-teaser/)** · **[Interactive demo](https://chengadi.science/projects/qtcl-video-teaser/#lab)** · [Results & scope](https://chengadi.science/projects/qtcl-video-teaser/#results)

![status](https://img.shields.io/badge/status-research%20preview-6d3fd1)
![type](https://img.shields.io/badge/type-public%20teaser-64748b)
![claim](https://img.shields.io/badge/claim-no%20advantage%20asserted-9aa6b8)

Selected visual results from a **private research prototype** exploring
**temporal consistency and motion coherence** for video generation and editing.

<p align="center">
  <img src="figures/gallery.png" width="460">
</p>

> Real or real-looking visual demos. &nbsp;·&nbsp; Private implementation. &nbsp;·&nbsp; Public teaser only.

## Visual previews

| Demo | Preview | Videos |
|---|---|---|
| Demo 1 | ![](media/demo1_preview.gif) | [before](media/demo1_before.mp4) · [after](media/demo1_after.mp4) |
| Demo 2 | ![](media/demo2_preview.gif) | [before](media/demo2_before.mp4) · [after](media/demo2_after.mp4) |
| Demo 3 | ![](media/demo3_preview.gif) | [before](media/demo3_before.mp4) · [after](media/demo3_after.mp4) |
| Demo 4 | ![](media/demo4_preview.gif) | [before](media/demo4_before.mp4) · [after](media/demo4_after.mp4) |
| Demo 5 | ![](media/demo5_preview.gif) | [before](media/demo5_before.mp4) · [after](media/demo5_after.mp4) |

## What this repository is

This repository is a public teaser for a private research prototype. It contains
selected visual outputs only. The technical implementation is not publicly released.

## What is included

- Short before/after MP4 demos.
- GIF previews for quick viewing on GitHub.
- A small visual gallery.
- A high-level non-technical summary ([RESULTS_SUMMARY_NON_ENABLING.md](RESULTS_SUMMARY_NON_ENABLING.md)).

## What is intentionally not included

- No source code.
- No formulas.
- No technical diagrams.
- No training details.
- No model checkpoints.
- No private reports.
- No evaluation tables.
- No implementation details.

## Research status

These demos are early research previews. They are not a product, not a benchmark
result, and not a state-of-the-art result. The goal of this public page is simply
to show selected visual outputs from an ongoing private research direction.

No advantage of any kind is asserted.

## Portfolio

Part of my research portfolio → [chen-quantum.github.io/projects](https://chen-quantum.github.io/projects)

## Contact

Chen Gadi
chengadi@mail.tau.ac.il

## Run the interactive preview

Scrub through 14 frames and move the divider between the original and processed clips in the [browser demo](https://chengadi.science/projects/qtcl-video-teaser/#lab).
To run the same controls locally, start `python3 -m http.server 8000 --bind 127.0.0.1` in the repository root and open [the local preview](http://127.0.0.1:8000/demo/).
The [interactive module](demo/lab.js) runs in your browser.
