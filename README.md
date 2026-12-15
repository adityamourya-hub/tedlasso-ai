# TedLasso AI

[![Rust 1.90 or newer](https://img.shields.io/badge/rust-1.90%2B-b7410e)](https://www.rust-lang.org/tools/install)
[![License](https://img.shields.io/badge/license-MIT%20or%20Apache--2.0-blue)](#license)

Run an open language model on your computer, chat with it in a browser, or call it from an app. When a model is too large for one machine, TedLasso AI can split the work across connected computers.

TedLasso AI is a fork of [SwarmLLM](https://github.com/enapt/SwarmLLM). It keeps the `swarmllm` executable, configuration paths, and network protocol so existing tools can connect.

## Choose where requests run

| Goal | Where to start |
| --- | --- |
| Chat in your browser | Open the dashboard, download a model that fits in memory, and select it in Chat. |
| Use your own computers together | Link them under **My Devices** and review private mode and LAN access. |
| Connect a coding assistant | Set its OpenAI-compatible base URL to `http://localhost:8800/v1` and copy your access token from Settings. |

> [!IMPORTANT]
> The default configuration joins the public peer network. Other computers can process requests, and your node can share model data and compute. Before using sensitive prompts, review the [network and private mode settings](config/default.toml) and verify where requests will run.

## Build and run

Install [Rust and Cargo](https://www.rust-lang.org/tools/install) and a native build toolchain. For GPU builds, see the [platform-specific build instructions](CONTRIBUTING.md#building-from-source).

```bash
# Requires Rust 1.90+
git clone https://github.com/adityamourya-hub/tedlasso-ai.git
cd tedlasso-ai
cargo build --release --locked
./target/release/swarmllm run --no-update-check
```

On Windows, run `.\target\release\swarmllm.exe run --no-update-check` after building. Keep the terminal open and visit [localhost:8800](http://localhost:8800) to finish setup.

**Why use `--no-update-check`?** The inherited updater still downloads SwarmLLM releases. This flag disables automatic updates for the current run so an upstream binary won’t replace your build. To update TedLasso AI, pull changes from this repository and rebuild.

## Send a first request

Copy **Settings → Access Token** into the `SWARMLLM_KEY` environment variable in a second terminal. Keep the token private. With the server running and a model available, try this request.

```bash
curl --fail-with-body http://localhost:8800/v1/chat/completions \
  -H "Authorization: Bearer $SWARMLLM_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "auto",
    "messages": [
      {"role": "user", "content": "Explain how two computers can share a language model in two sentences."}
    ]
  }'
```

Use a specific model ID from the dashboard in place of `auto` to select a model. See the [OpenAI-compatible API](docs/book/src/api/openai.md), [Anthropic Messages](docs/book/src/api/anthropic.md), and [MCP guide](docs/book/src/api/mcp.md) for more integrations.

## Development

```bash
# Run the dashboard and shared type tests
cargo test --locked -p swarmllm-frontend -p swarmllm-types

# Run the main development test suite
cargo dev-test
```

Read the [architecture overview](docs/ARCHITECTURE.md) or [contribution guide](CONTRIBUTING.md). Report bugs in [TedLasso AI issues](https://github.com/adityamourya-hub/tedlasso-ai/issues).

## Credits and license

Based on [SwarmLLM at fdb628ea5](https://github.com/enapt/SwarmLLM/tree/fdb628ea5) by enapt and contributors. The [upstream performance results](docs/UPSTREAM_RESULTS.md) describe that project’s builds. This fork uses an updated Rust dependency lockfile.

Available under either the [MIT License](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE). See the [frontend credits](frontend/LICENSE-THIRD-PARTY.md) and [NVIDIA CUDA notice](NOTICE-NVIDIA-CUDA.txt) for third-party components.
