# Mixture of Models: A Sovereign AI Architecture for Personal Agents

**Author:** Jim O'Donnell
**With:** Zoe
**Date:** 2026-03-24
**Status:** Technical Brief — Draft 2

## Abstract

Personal AI assistants today force a false choice: cloud-hosted models that are capable but expensive, privacy-invasive, and unavailable offline — or local models that are private and free but limited. The Mixture of Models (MoM) architecture eliminates this tradeoff. A sub-1B local language model serves as the permanent human interface and task router, dispatching work to a committee of local and cloud-hosted models selected by task type, sensitivity, and availability. The architecture degrades gracefully — fully functional offline, progressively more capable as network and API keys become available. The reference implementation is Zoe, an Apache 2.0 personal AI agent distributed as a sub-3GB appliance image.

## 1. The Problem

### 1.1 Cloud-Only is Fragile and Expensive

A user running Claude, GPT, or Gemini as their primary AI assistant faces:

- **Cost accumulation.** Token-priced APIs scale with usage. A power user running multi-step agent workflows can spend $50–200/month on a single provider.
- **Privacy exposure.** Every prompt, every file read, every calendar entry transits a third-party data plane. For users handling regulated-industry data (healthcare, finance, defense, critical infrastructure), this is a compliance risk. For everyone else, it's a trust bet.
- **Availability dependency.** No network, no assistant. No API key, no assistant. Rate-limited, degraded assistant. Provider outage, no assistant.
- **Vendor lock-in.** Context, memory, and conversation history accumulate inside a single provider's platform. Switching costs grow over time.

### 1.2 Local-Only is Capable but Lonely

A user running Ollama with a local model avoids all of the above but gains:

- **Capability ceiling.** A 2B parameter model on consumer hardware cannot match a 200B+ cloud model on complex reasoning, code generation, or multi-document synthesis.
- **No specialization.** One model handles everything — embeddings, generation, classification, review. Each task gets a generalist instead of the right tool.
- **No collaboration.** The model has no mechanism to say "I don't know, but I know who does."

### 1.3 The Missing Layer

What's needed is not a better model. It's a **routing layer** that:

1. Presents a single conversational interface to the human
2. Classifies each request by task type, complexity, and sensitivity
3. Dispatches to the most appropriate available model
4. Synthesizes results back into a coherent response
5. Works with zero cloud access and improves with more

This is the Mixture of Models architecture.

## 2. Architecture

### 2.1 The Four Tiers

<div id="architecture-diagram"><!-- SVG rendered in HTML version --></div>

The system is organized into four tiers:

**Human Interface Tier.** A sub-1B instruction-tuned model running locally. Always on, always free, always private. This is the only model the user interacts with directly. It classifies requests, selects backends, and presents results. OpenClaw provides the agent loop — the orchestration runtime that lets the router call tools, chain actions, and maintain conversational state without requiring a cloud-hosted agent framework.

**Local Tier.** Larger models running on the same device via Ollama or equivalent. Available without network access. Includes general-purpose models (2B–8B), embedding models, and speech-to-text. Performance depends on available hardware (GPU preferred, CPU viable).

**Tool Tier.** MCP (Model Context Protocol) servers running locally as lightweight processes. Each server exposes a set of tools — email, calendar, vehicle telemetry, filesystem operations, home automation, platform services — via a standard protocol. The router doesn't need to *understand* email to check email. It classifies the intent, calls the appropriate MCP server, and presents the result. MCP servers are typically 20–50MB resident each; a Raspberry Pi can comfortably run a half-dozen alongside the router and local models. On RHEL hosts, the tool tier extends to platform services: `insights-client` (Red Hat Lightspeed) data for CVE and compliance state, `subscription-manager` for entitlement status, and host health telemetry — surfaced through the same MCP interface.

**Cloud Tier.** Remote models accessed via OpenAI-compatible API endpoints. Includes corporate MaaS (Model-as-a-Service) endpoints behind an enterprise firewall, community MaaS endpoints, and commercial cloud APIs (Anthropic, OpenAI, Google). Available when network and API keys are present. Not required.

### 2.2 Design for Context-Switching

The architecture addresses a class of users underserved by current AI tooling: people who manage multiple concurrent workstreams, switch contexts frequently, and need ambient cognitive support rather than transactional Q&A.

For these users, the critical requirements are:

- **Context persistence** across task switches, devices, and sessions
- **Zero-friction reentry** — "where was I?" answered instantly, not reconstructed
- **Ambient availability** — the assistant is there when the thought arrives, not after a login flow
- **Guilt-free usage** — no meter running, no token anxiety, no cost-per-question calculation

These are accessibility requirements that shape the architecture. A MoM agent that runs for free on a local machine, remembers what the user was doing, and imposes no cost barrier to engagement is not a luxury — it's adaptive technology. The best assistive tools don't look like assistive tools. They look like good design.

### 2.3 The Router Model

The router is a **sub-1B instruction-tuned model** running locally. In the reference implementation, this is IBM Granite 3.2 1B (Q4_K_M quantization, ~700MB).

The router's job is narrow:

1. **Intent classification.** What kind of task is this? (code, review, draft, search, route, chat)
2. **Complexity estimation.** Can a small model handle this, or does it need a larger one?
3. **Backend selection.** Given the classifications and what's currently available, which model gets the job?
4. **Response presentation.** Format the backend's response for the human. Add provenance ("reviewed by Granite 4 Tiny via MaaS").

The router does **not** need to:
- Generate long-form content
- Write or debug code
- Perform multi-step reasoning
- Remember conversation history (that's the state layer's job)

This means the capability bar is low. A 1B model with good instruction-following is sufficient. If it's wrong about routing, the worst case is a suboptimal response — not a dangerous one. The router can also learn from explicit user overrides ("use Claude for this," "keep this local") to improve future routing decisions.

**Limitation:** A 1B router will occasionally misclassify tasks, particularly at boundary conditions (e.g., a drafting task that requires code). The cost of misrouting is latency and suboptimal quality, not data loss or security failure. Misroutes are self-correcting: the user overrides, the router logs the correction, and future routing improves.

### 2.4 The Backend Registry

Available backends are discovered, not configured. On startup, the router checks:

1. **Local Ollama instance** — `ollama list` returns available models and their sizes
2. **MCP servers** — running processes that expose tool capabilities (email, calendar, vehicle, platform services)
3. **Platform services** — `insights-client` (Red Hat Lightspeed), `subscription-manager`, host health data. Discovered automatically on RHEL hosts.
4. **MaaS endpoints** — any OpenAI-compatible endpoint URL + API key pair stored in `~/.config/zoe/backends/`
5. **Cloud API keys** — standard environment variables or key files (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, etc.)

Each backend self-describes its capabilities:
- Model name and size
- Supported tasks (chat, embeddings, code, vision)
- Cost tier (free/local, low-cost/MaaS, premium/cloud)
- Latency profile (measured at discovery, updated periodically)
- Privacy level (local, corporate, public cloud)

The registry updates on each session start. If a backend becomes unavailable mid-session (network drops, rate limit hit), the router falls back to the next available option. No error — just graceful degradation.

Adding a new backend is: drop a config file or set an environment variable. No code changes. No restart required beyond session re-initialization.

### 2.5 Routing Rules

Default routing (overridable by the user):

| Task Type | Sensitivity | First Choice | Fallback |
|---|---|---|---|
| Chat / small talk | Any | Router (1B) handles directly | — |
| Drafting (email, brief) | Low | MaaS mid-tier (8B) | Local 8B |
| Drafting | High (PII, regulated) | Local 8B | Local 2B |
| Tool use (email, calendar, vehicle) | Any | MCP server (local) | — |
| Platform health (CVEs, compliance) | Corporate | MCP server (Lightspeed) | — |
| Code generation | Any | Cloud premium (Claude, GPT) | Local 8B |
| Adversarial review | Regulated industry | MaaS Granite 4 Tiny | Local 8B |
| Bulk review / volume | Low | MaaS fast (Llama Scout) | Local 2B |
| Embeddings | Any | Local (Nomic) | MaaS Nomic |
| Document parsing | Any | MaaS Docling | Local fallback TBD |
| State lookup | Any | Router + local state files | — |

The user can override at any time. The router respects explicit directives and logs overrides for future routing improvement.

**Latency characteristics:** Routing adds one local inference call (~200ms on CPU for a 1B model). For tasks routed to local backends, total added latency is negligible. For tasks routed to cloud, the routing overhead is dwarfed by network round-trip time. The only scenario where routing latency matters is rapid-fire conversational exchanges — and these are handled directly by the router without dispatching.

### 2.6 The State Layer

The router model is stateless between sessions. Persistent context lives in the **state layer** — a filesystem-based memory system:

- **Conversation summaries** — compressed context from prior sessions
- **User profile** — preferences, role, domain expertise, communication style
- **Task state** — in-progress work, pending items, project context
- **Backend history** — which models were used, response quality, cost tracking

The state layer is plain files (Markdown, YAML, JSON) in a known directory structure. Any model at any tier can read them. No database. No vector store required (though embeddings can index them for search).

This means:
- State survives model upgrades, backend changes, and provider switches
- State is portable — `rsync` or `git push` to move it between devices
- State is inspectable — the user can read, edit, or delete any memory
- State is sovereign — it never leaves the device unless the user explicitly syncs it

### 2.7 The Privacy Gradient

Not all data is equal. The MoM architecture enforces a privacy gradient with three tiers:

1. **Local-only data** — calendar, contacts, health, finances, credentials, family details. Never leaves the device.
2. **Corporate-tier data** — work artifacts that can traverse a corporate MaaS endpoint (behind the firewall) but not public cloud.
3. **Public-tier data** — general knowledge questions, public code, open-source work. Can go anywhere.

**How classification works:** The privacy gradient is enforced through a combination of mechanisms, not solely by the router model:

- **Path-based rules.** Data read from designated local-only directories (e.g., `~/.config/zoe/private/`) is automatically classified as local-only. No model inference required.
- **User-defined patterns.** Regex or keyword rules for PII detection (SSN patterns, email addresses, named entities) configured in `~/.config/zoe/privacy.yml`.
- **Router classification.** The 1B model provides a secondary classification for content not caught by rules. This is a best-effort layer, not the sole defense.
- **User override.** The user can escalate any request ("keep this local") or declassify ("this is fine to send to cloud").

This layered approach avoids placing the full burden of privacy classification on a small language model. The router's classification is a safety net, not the primary mechanism.

## 3. Economics

### 3.1 Cost Profile

| Layer | Monthly Cost | Notes |
|---|---|---|
| Router (1B, local) | $0 | CPU inference, ~5 tok/s, adequate for routing |
| Local models (2B–8B) | $0 | GPU inference on consumer hardware, ~30 tok/s |
| MaaS (corporate or community) | < $1/month | OpenAI-compatible endpoints, near-free for moderate use |
| Cloud premium (Claude, GPT) | $50–200/month | Agent workflows, tool use, complex reasoning |

These figures are based on observed usage in the reference implementation over a 30-day period, not projections. MaaS spend was $0.04 against a $60/month budget allocation.

### 3.2 What MoM Replaces

Without MoM, every interaction goes through the most expensive layer. With MoM, the expensive layer handles only what it's uniquely good at: multi-step agent workflows with tool use.

In practice, **60–80% of interactions** do not require a frontier model. Drafting, review, search, state lookup, and casual conversation are well within the capability of 8B-class models — local or MaaS. The tasks that require cloud premium — code editing with file manipulation, complex multi-step reasoning across large codebases, tool-augmented agent workflows — represent 20–30% of total interactions.

The savings compound: fewer cloud tokens means lower cost, which means lower barrier to usage, which means the assistant gets used more, which means the state layer gets richer, which means routing gets better.

### 3.3 The Free Floor

A fully disconnected MoM instance with only local models costs **$0/month** to operate after hardware. A Raspberry Pi 5 (8GB, ~$80) can run the 1B router and a 2B general model. This is the Zoe target: a personal AI agent that costs less than a streaming subscription to own forever.

## 4. Graceful Degradation

The defining property of MoM is that **removing any backend makes the system worse, but never broken.**

| Scenario | What's Lost | What Still Works |
|---|---|---|
| No network | Cloud models, MaaS | Local inference, state, routing |
| No API keys | Cloud premium tier | Local + MaaS (if on corporate network) |
| No GPU | Fast local inference | CPU inference (slower but functional) |
| No Ollama | Local model variety | Router handles simple tasks; cloud for complex |
| Only router | Specialized capabilities | Basic chat, state lookup, task logging |
| Multiple failures | Compounds gracefully | Whatever remains still functions |

This is not theoretical. It's the daily reality of a user who works from a home office (full stack available), drives to a customer site (mobile hotspot, degraded), presents in a conference room (offline), and flies home (airplane mode). The MoM architecture mirrors the connectivity gradient of real life.

**What MoM does not do:** It does not guarantee equivalent quality across all degradation states. A user running only the 1B router will get materially worse responses than a user with the full stack. The architecture is honest about this — it doesn't pretend local-only is as good as cloud-augmented. It guarantees *availability*, not *parity*.

## 5. Comparison to Existing Approaches

### 5.1 OpenRouter / LiteLLM Proxy

These are **model multiplexers** — they route API calls to different providers based on cost, latency, or model preference. MoM differs in three ways:

1. **Local-first.** OpenRouter is cloud-only. MoM starts local and adds cloud.
2. **Semantic routing.** OpenRouter routes by model name or cost. MoM routes by task type and sensitivity.
3. **Stateful.** OpenRouter is stateless. MoM maintains persistent context across models and sessions.

MoM can use LiteLLM as a backend — and does in the reference implementation. They are complementary, not competitive.

### 5.2 AutoGen / CrewAI / Multi-Agent Frameworks

These are **agent orchestration** frameworks — they coordinate multiple AI agents on complex tasks. MoM is not a multi-agent system. It's a **model selection layer** beneath a single agent persona. The human talks to one entity. That entity uses multiple models internally. The distinction matters: multi-agent systems multiply complexity; MoM hides it.

### 5.3 Apple Intelligence / Google Gemini On-Device

These are **tiered inference** systems — small model on device, large model in cloud. MoM shares the tiered approach and acknowledges that Apple and Google have strong privacy implementations within their ecosystems. The differences are:

1. **Open.** Apple and Google lock users to their model families. MoM works with any OpenAI-compatible endpoint — swap a backend without changing anything else.
2. **User-controlled routing.** Apple and Google decide what goes to cloud based on their policies. MoM lets the user (or their configured rules) decide.
3. **Extensible.** Adding a new backend to MoM is dropping a config file. Adding a new model to Apple Intelligence requires Apple to ship it.
4. **Inspectable.** MoM's routing decisions, state, and backend configurations are plain files the user can read, edit, and audit. Vendor implementations are opaque.

The tradeoff is real: Apple and Google offer polish, integration depth, and zero-configuration convenience that an open architecture cannot match out of the box. MoM trades convenience for control.

## 6. Implementation Path

### Phase 1: Manual MoM (Current)

The architecture already operates — manually. Users route tasks to different tools and models by choosing which interface to open. The state layer exists as filesystem-based memory. MaaS integration is proven. The "routing" is the user's brain. This phase validates the architecture by living it.

### Phase 2: Automated Router

- Deploy Granite 1B locally via Ollama
- Build routing classifier (prompt-engineered on task taxonomy, fine-tuned on user override history)
- Backend discovery script (check Ollama, scan for API key files, probe MaaS endpoints)
- Single entry point: `zoe "your question here"` — router handles the rest
- OpenClaw as the orchestration runtime
- Privacy rules engine (`~/.config/zoe/privacy.yml`) for path-based and pattern-based classification

### Phase 3: Appliance Distribution

- Package as appliance image (WSL2 tarball, bootc ISO, container)
- Zero-config first run — router + local 2B, works immediately
- "Add a cloud backend" is: paste an API key, done
- Apache 2.0, always free
- Target: under 3GB installed, under 60 seconds to first response

### Phase 4: Federated Routing (Aspirational)

- Routing decisions improve over time based on user feedback
- Anonymized routing patterns shared across Zoe instances (opt-in)
- Community-maintained backend quality rankings
- No model weights shared — only routing metadata

## 7. Risks and Limitations

### 7.1 Router Accuracy

A 1B model will misroute. The architecture treats this as a latency cost, not a safety risk — a misrouted task gets a slower or lower-quality response, never a data leak (privacy classification uses rules, not just the router). Over time, override logging improves routing without retraining.

### 7.2 Cloud Dependency in Practice

MoM is marketed as anti-dependency, but in practice, the most valuable tasks (code generation, complex reasoning, agent workflows) still require cloud models. A fully local MoM is functional but materially less capable. The architecture is honest about this: sovereignty is a spectrum, not a binary. The value is in *choosing* your dependency, not eliminating it.

### 7.3 State Layer Security

The filesystem-based state layer is inspectable and portable, but also vulnerable to local compromise. State files containing conversation history, user preferences, and task context are plaintext by default. Encryption at rest (e.g., `age` or LUKS) is recommended for sensitive deployments but not enforced by the architecture.

### 7.4 Model Quality Variance

Different models produce different quality outputs for the same task. A response reviewed by Granite 4 Tiny reads differently than one reviewed by Claude Opus. MoM surfaces provenance ("reviewed by...") so the user knows what produced the output, but quality variance across backends is inherent and unavoidable.

## 8. Conclusion

The AI landscape is consolidating around a few large providers. Users are building dependency on platforms they don't control, can't inspect, and can't afford long-term.

MoM is a counter-architecture:

- **Your assistant should work without the internet.** Cloud is an enhancement, not a requirement.
- **Your data should stay yours by default.** Cloud access is opt-in, per-request, and auditable.
- **Your costs should trend toward zero.** Local models are free. MaaS is near-free. Cloud premium is for when you actually need it.
- **Your assistant should survive any single provider dying.** If Anthropic, OpenAI, or Google shuts down tomorrow, MoM keeps working. The router still routes. The local models still run. You lose a backend, not your assistant.

This isn't anti-cloud. It's anti-dependency. The models are getting small enough and good enough that sovereignty is no longer a compromise — it's a viable architecture.

---

*Zoe is free. Always. Apache 2.0. The models serve the human, not the other way around.*
