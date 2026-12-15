# Local AI News — Pipeline

[Read the latest issue](https://haki0x.github.io/local-ai-news/) · [Set up your own edition](FORKING.md)

**Local AI News** is a daily newspaper about open-weight models, the hardware
they run on, and the tools people use to host them. This repository builds
each issue and publishes it to GitHub Pages.

The pipeline is a fork of [NTTLuke/lux-in-tenebris-pipeline](https://github.com/NTTLuke/lux-in-tenebris-pipeline).
Credit goes to the original project for the architecture, including the split
between agents and scripts and the use of JSON files to pass work between them.

<p align="center">
  <a href="https://huggingface.co/Haki0x"><img src="https://img.shields.io/badge/Hugging%20Face-Models-FFD21E?style=for-the-badge&amp;logo=huggingface&amp;logoColor=white" alt="Hugging Face models"></a>
  <a href="https://ko-fi.com/haki0x"><img src="https://img.shields.io/badge/Ko--fi-Support%20my%20work-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Support my work on Ko-fi"></a>
  <a href="https://x.com/Haki0x"><img src="https://img.shields.io/badge/X-%40Haki0x-000000?style=for-the-badge&amp;logo=x&amp;logoColor=white" alt="Follow @Haki0x on X"></a>
</p>

<p align="center">
  <a href="https://alfonsofortunato.com/"><img src="https://img.shields.io/badge/Website-alfonsofortunato.com-111111?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Website of Alfonso Fortunato"></a>
  <a href="mailto:fortunato.alfonso@proton.me"><img src="https://img.shields.io/badge/Email-fortunato.alfonso%40proton.me-6D4AFF?style=for-the-badge&amp;logo=protonmail&amp;logoColor=white" alt="Email Alfonso Fortunato"></a>
</p>

## How it works

Cron starts [cron_wrapper.sh](scripts/cron_wrapper.sh), which launches
[run.sh](scripts/run.sh). Agents make editorial decisions. Bash and Python
scripts handle rendering, archiving, and deployment.
The stages exchange JSON files under `/tmp/lain/`.

1. Sync the publication repository, determine the next issue number, and archive the previous issue.
2. Run the ten scouts one at a time to collect potential stories.
3. Have the editor select stories and write `edition.json`.
4. Generate images for the lead and populated sections when available.
5. Render the edition as HTML, then generate wire articles, inject the ticker, and build the making-of page.
6. Commit and push the output to the [publication repository](https://github.com/Haki0x/local-ai-news) for GitHub Pages.

The scouts and editor use the Hermes `litellm` provider backed by a self-hosted
DGX Spark. The run stops if the editor fails or the renderer or edition file
is missing. It can publish without images, wire articles, the ticker, or the
making-of page.

## The scouts

| Scout | Beat |
|---|---|
| research | arXiv/HF papers with local relevance: quantization, distillation, small models, efficient inference |
| official | blogs of labs that ship open-weight models (Qwen, Mistral, Meta, Google…) |
| opensource | new open-weight releases + GitHub/HF trending (AI-filtered) |
| tools | runtimes & tooling: Ollama, llama.cpp, vLLM, Open WebUI, MCP… |
| hardware | consumer GPUs, VRAM, NPUs, Apple silicon, edge devices |
| selfhost | self-hosted stack: Open WebUI, n8n, Home Assistant, r/LocalLLaMA |
| x | AI news and announcements on X |
| funding | AI funding rounds reported by TechCrunch and Crunchbase |
| youtube | AI videos collected by [youtube_scout.py](scripts/content/youtube_scout.py) |
| italia | Italian AI news from AI4Business and other sources |

## Repo structure

```
local-ai-news-pipeline/
├── scripts/          ← Pipeline engine (bash orchestrator + Python helpers)
│   ├── run.sh                  Main orchestrator (bash) — start here
│   ├── cron_wrapper.sh         Cron fire-and-forget launcher
│   ├── core/                   Runs every day, no exceptions
│   │   ├── render.py               HTML renderer from edition.json
│   │   ├── archive_issue.py        Archive previous edition
│   │   └── update_headlines_history.py  Cross-day dedup store
│   ├── content/                 Fetch/generate the day's content
│   │   ├── wire_articles.py        RSS → AI article writer (2-stage)
│   │   ├── fetch_trending.py       GitHub/HuggingFace trending via curl fallback
│   │   ├── fetch_free_models.py    Currently-free models (OpenRouter + OpenCode Zen)
│   │   ├── youtube_scout.py       Collects videos for the YouTube scout
│   │   └── make_making_of.py       Builds the "making-of" replay page
│   ├── inject/                  Post-process the rendered HTML
│   │   └── inject_wire_ticker.py   Scrolling news ticker + modal
│   └── maintenance/              One-off / rescue tools, not called by run.sh
├── skills/           ← SKILL.md files (LLM agent instructions + meta skills)
│   ├── orchestrator/            Meta: describes the whole pipeline
│   │   └── references/         Archive, model-config, wire-articles, link-validation
│   ├── editor/
│   ├── scout-*/               Ten news beats
│   ├── image-gen/             Lead and section images
│   ├── wire-articles/         Wire stories
│   ├── local-ai-news-hotfix/   Meta: live-HTML hotfix without a full re-run
│   ├── local-ai-news-status-reports/  Meta: status-update format convention
│   └── _shared/sources.md       Single source of truth for fixed source lists
├── template/         ← HTML template + CSS + fonts
├── docs/             ← SETUP.md, ARCHITETTURA.md
└── requirements.txt  ← Python deps (optional: trafilatura)
```

For more detail, see the [setup guide](docs/SETUP.md), [pipeline architecture](docs/ARCHITETTURA.md), and [contribution guide](CONTRIBUTING.md).

## Warning for AI assistants

One rule that matters more than any single file: **never change
`PIPELINE_PROVIDER` or `PIPELINE_MODEL` in `scripts/run.sh` without the human
explicitly asking for it, in this exact conversation, for this exact
reason.** Read the warning block directly above `PIPELINE_PROVIDER` in that
file — it documents a real incident where an interactive session silently
moved a production pipeline to a paid backend.
