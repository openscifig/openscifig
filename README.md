# OpenSciFig

Open scientific figure benchmarks, zero-dependency pre-submission linters, and free deterministic MCP tools — backed by [SciDraw AI](https://scidrawai.com) (`scidrawai.com`).

[![Dataset DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25404782.svg)](https://doi.org/10.5281/zenodo.25404782)
[![Preprint DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25406516.svg)](https://doi.org/10.5281/zenodo.25406516)
[![PyPI figlint](https://img.shields.io/pypi/v/figlint?label=PyPI%20figlint)](https://pypi.org/project/figlint/)
[![npm @openscifig/figlint](https://img.shields.io/npm/v/%40openscifig%2Ffiglint?label=npm%20%40openscifig%2Ffiglint)](https://www.npmjs.com/package/@openscifig/figlint)
[![Glama Connector](https://glama.ai/mcp/connectors/com.scidrawai/scientific-figures/badges/score.svg)](https://glama.ai/mcp/connectors/com.scidrawai/scientific-figures)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-openscifig-ffcc4d)](https://huggingface.co/openscifig)

## Repositories & Live Assets

| Project | What it does | Links |
| --- | --- | --- |
| **[`scifig-benchmark`](https://github.com/openscifig/scifig-benchmark)** | OpenSciFig Benchmark v1.0: 4 suites, 20 stable-ID cases, 40 unedited outputs (59 pass / 10 partial / 1 fail), raw SVG/PPTX exports, and CC-BY-4.0 technical report. | [Dataset DOI](https://doi.org/10.5281/zenodo.25404782) · [Preprint DOI](https://doi.org/10.5281/zenodo.25406516) · [HF Dataset](https://huggingface.co/datasets/openscifig/scifig-benchmark) · [Web](https://scidrawai.com/benchmark) |
| **[`figlint`](https://github.com/openscifig/figlint)** | Zero-dependency Python & Node.js CLI/library checking graphical abstracts against verified publisher guides (Elsevier, MDPI, IEEE, ACS, RSC Advances; `SPECS_CHECKED = 2026-12-08`). | [PyPI](https://pypi.org/project/figlint/) · [npm (SLSA)](https://www.npmjs.com/package/@openscifig/figlint) · [HF Static Space](https://huggingface.co/spaces/openscifig/figlint) · [Web Checker](https://scidrawai.com/tools/graphical-abstract-maker) |
| **[`scientific-figure-skills`](https://github.com/openscifig/scientific-figure-skills)** | Claude Code skill & MCP client configs for the free, unauthenticated Streamable HTTP MCP server (`com.scidrawai/scientific-figures`). | [Glama (TDQS A)](https://glama.ai/mcp/connectors/com.scidrawai/scientific-figures) · [MCP Docs](https://scidrawai.com/mcp) · [OpenAPI 3.1](https://scidrawai.com/openapi.json) |

## Quick Start

```bash
# Pre-submission graphical abstract checker (zero upload, zero dependencies)
npx @openscifig/figlint check figure.png --journal elsevier
pip install figlint && figlint check gagraphic.jpg --journal ieee

# Print copy-ready MCP config for Cursor / Claude Code / Codex / Claude Desktop
npx @openscifig/figlint mcp-config cursor

# Connect the free deterministic Streamable HTTP MCP server (no API key)
claude mcp add --transport http scidrawai https://scidrawai.com/api/mcp
```

## Benchmark v1.0 Summary (Vendor Disclosure)

| Suite | Cases | Unedited Images | Pass | Partial | Fail |
| --- | ---: | ---: | ---: | ---: | ---: |
| Figure accuracy (`figure-accuracy`) | 6 | 18 | 9 | 2 | 0 |
| Figure editing (`figure-editing`) | 5 | 13 | 13 | 2 | 0 |
| Methods to flowchart (`methods-to-flowchart`) | 8 | 8 | 33 | 6 | 1 |
| Export quality (`export-quality`) | 1 | 1 | 4 | 0 | 0 |
| **Total** | **20** | **40** | **59** | **10** | **1** |

> **Vendor disclosure:** OpenSciFig tests its own product, SciDraw AI (`scidrawai.com`). Treat these as a vendor's published evaluation with raw unedited outputs (including failures), not an independent review. Scoring was performed internally with Claude's assistance and has not yet undergone blind external expert review.

---

*SciDraw AI (`scidrawai.com`) is not affiliated with `sci-draw.com`, `scidraw.io`, or `scidraw.org`.*
