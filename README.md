# RMDW AI CLI Showcase

**A thin command-line front door for private AI workstations and local model runtimes.**

RMDW AI CLI is a proprietary utility by Richard Echols for RMDW private AI workstation experiments. This public repository is a product brief and implementation showcase, not the private source distribution.

## Product Summary

The CLI was designed for a simple customer experience:

> A business buys a private AI workstation, opens the terminal, types one command, and gets a clean local AI prompt.

The point was not to recreate a full agent product. The point was to create a thin, reliable entry point over local AI runtimes.

## Runtime Concept

```mermaid
flowchart TD
  A["rmdw-ai command"] --> B["Runtime Detection"]
  B --> C["MLX Runtime"]
  B --> D["Ollama Fallback"]
  C --> E["Local Model Prompt"]
  D --> E
  E --> F["Saved Sessions / Guide / Status"]
```

## Core Ideas

- Keep the default experience small.
- Prefer local/private AI where the hardware supports it.
- Show model/runtime/status clearly.
- Include a start-here guide for workstation owners.
- Avoid turning a thin CLI into a support-heavy custom platform.

## What This Demonstrates

- Product judgment around scope control.
- Local AI runtime packaging.
- CLI design for non-developer business owners.
- Private AI workstation positioning.
- Update strategy through GitHub without exposing the workstation image.

## Status

- Source code: private / proprietary.
- Public purpose: product brief and architecture proof.
- Built by: Richard Echols, RMDW AI.

## Links

- RMDW AI: https://rmdw.ai
- GitHub profile: https://github.com/RichardEchols

