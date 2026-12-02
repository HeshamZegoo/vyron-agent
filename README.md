# VYRON

**Your Intelligence. Your Agent. Your Rules.**

VYRON is a modular personal AI stack that brings together persistent memory, voice interaction, an animated visual interface, and optional hand-gesture controls.

**Copyright © 2026 VYRON. Developed by HeshamZegoo.**

## What VYRON includes

- **Memory:** persistent notes and context stored as readable files.
- **Voice:** talk to your agent and hear spoken responses.
- **Visual interface:** an animated visualizer that reflects idle, listening, thinking, and speaking states.
- **Optional hands:** webcam-based hand interaction for supported workflows.

Each component can be installed separately. The setup guide coordinates installation and connects the components.

## Current runtime status

This repository is a rebranded and modified fork of an existing AGPL-licensed stack. The current installer and voice-agent workflow still rely on Claude Code. **Selectable providers and models (such as OpenAI, OpenRouter, Groq, Ollama, and custom OpenAI-compatible endpoints) are not implemented yet in this branding update.** Provider independence is a planned VYRON engineering task; this README does not claim it is already available.

## Installation

The setup currently requires Claude Code. Install and sign in to Claude Code first, then clone VYRON.

### macOS / Linux

```bash
mkdir -p ~/my-agent && cd ~/my-agent
git clone https://github.com/HeshamZegoo/vyron-agent
cd vyron-agent
claude "set me up"
```

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\my-agent" | Out-Null
Set-Location "$HOME\my-agent"
git clone https://github.com/HeshamZegoo/vyron-agent
Set-Location vyron-agent
claude "set me up"
```

The setup assistant will guide you through selecting components and configuring the stack. Component requirements vary; read each component's own README before installing optional hardware-dependent features.

## After setup

- Use the generated **Chat** shortcut for text interaction.
- Use **Talk** for voice and the visual interface.
- Use the optional hands launcher if you installed that component.
- Keep your configuration files and memory data backed up.

## Repository layout

- `fullstack-agent.md` — VYRON setup workflow.
- `start.sh` / `start.bat` — launch installed components.
- `update.sh` / `update.bat` — update guidance and component updater.
- `TROUBLESHOOTING.md` — cross-component troubleshooting.

## License and upstream notices

VYRON modifications and branding: **Copyright © 2026 VYRON. Developed by HeshamZegoo.**

This repository is derived from software originally distributed under the **GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)**. The original copyright and license notices are retained where required. The complete license text is in [LICENSE](LICENSE). If you distribute modified versions or make them available over a network, comply with the AGPL, including its applicable source-code and notice requirements.

VYRON does not claim authorship of the upstream components it installs. Their respective licenses and notices continue to apply.
