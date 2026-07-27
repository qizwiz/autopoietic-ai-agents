# Autopoietic AI Agents

An experiment in multi-agent orchestration against the Azure OpenAI Assistants API.

> **Accuracy note (2026-07-27).** An audit of this repo found the original feature list claimed
> capabilities the code does not implement. The list below has been corrected to describe what the
> source actually does. The name "autopoietic" describes the intent behind the experiment, not a
> property of the implementation. Corrections are itemised in [ACCURACY.md](ACCURACY.md).

## What this actually does

- **Real API calls**: agents run against the Azure OpenAI Assistants API (threads, runs, tool outputs)
- **Multiple agent roles**: five role definitions that share assistant configuration; the role name is
  passed in the prompt, and each role supplies its own `tools` array
- **Voice output**: role-specific macOS `say` voices
- **Emacs integration**: an `execute_emacs` tool
- **Tool selection**: a static skill-to-tool table (`generateDynamicTools`) — tools are *selected* from
  a fixed set, not synthesised at run time

## Not implemented (was previously claimed here)

- **Self-modification / autopoiesis.** No code path reads, mutates, reloads or re-executes this
  program's own source. There is no fitness function, mutation operator, or generation loop.
- **JIT capability creation.** `generateDynamicTools` is a hardcoded `Map` lookup keyed by skill string.
- **Per-agent personalities.** The authored personality prose is assigned to a local object and is
  never sent in any request body (no `additional_instructions` is used).

## Quick Start

1. Ensure Azure CLI is installed and authenticated: `az login`
2. Run the demo: `node simple-task-demo.js`
3. Start autonomous agent: `node truly-autonomous-agent.js` 
4. Launch multi-agent system: `node ultimate-multi-agent-system.js`

## Authentication

Uses Azure CLI authentication - no hardcoded API keys required.

## Repository URL

https://github.com/qizwiz/autopoietic-ai-agents