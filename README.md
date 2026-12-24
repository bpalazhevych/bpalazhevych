<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Bohdan Palazhevych, independent AI developer. Three lanes show two agents taking turns on one laptop, with a pause while it cools." width="100%">
</picture>

I build automation that runs on one consumer laptop (GTX 1650, 16 GB RAM, Windows 11) and work from Alberta, Canada.
My main project is **JARVIS**, a private system in which several AI agents share that machine, a local model answers what
it can, and cloud models get the rest. I publish the parts that are useful on their own.

## Open source

| Project | What it does | Status |
|---|---|---|
| [thermal-gate](https://github.com/bpalazhevych/thermal-gate) | Reads Windows temperatures without admin rights and holds heavy jobs while the machine is hot. | alpha |

It uses only the Python standard library.

## What I work on

- **Local-first AI:** a small model on a 4 GB GPU, and rules for when a cloud call is worth it
- **Multi-agent orchestration:** task handover between Claude Code and Codex, with evidence for every "done"
- **Consumer hardware:** keeping inference, rendering and tests within the thermal limits of a laptop

**Tools:** Python, SQLite, Windows APIs through ctypes, Ollama, FFmpeg, Claude Code, Codex CLI

I write most code together with AI coding agents. Each repository says so and shows what was tested and what was not.

## Next

- Collect `thermal-gate read` reports from other laptops
- Contribute Windows sensor reports to existing monitoring tools

If `thermal-gate read` shows something odd on your laptop, please open an issue in that repository.
