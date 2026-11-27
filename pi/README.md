# Pi Dotfiles

Configuration files and scripts for my Pi setup.

## Install `pi` agent

```bash
npm i @mariozechner/pi-coding-agent
```

To update:

```bash
npm install -g @mariozechner/pi-coding-agent
```

## Dependencies

- A llama.cpp server on the tailnet is the local LLM backend. `agent/models.json` does not list it. Install `pi-llama`. The URL is not stored here (this repo is public). The private homelab repo has `~/.config/homelab/llama.env`, sourced from `zsh/.zshrc`. Restart pi; the running alias shows up under the `llama-cpp` provider. On omarchy, `http://localhost:9931/v1` also works. The server itself is not set up by this repo.
