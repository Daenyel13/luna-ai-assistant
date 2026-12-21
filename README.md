# Luna — AI Assistant & Workflow Orchestration

Luna is a privately developed AI assistant and workflow orchestration system designed to turn supported natural-language requests into structured, controlled actions. It combines multi-provider AI inference, voice interaction, persistent context, a dedicated operational workspace, and integration with external automation workflows.

This repository is a technical case study demonstrating the system's architecture, validated capabilities and a practical business automation use case. The implementation is private; this is not an open-source software distribution.

## System overview

Luna's dedicated Work workspace provides a centralized interface for AI interaction, workflow execution, specialist agents, provider selection, and system monitoring.

![Luna Work Dashboard](luna-work-dashboard.png)

## The problem

AI chat interfaces can answer questions, but operational work often requires separate tools for managing tasks, accessing information, running workflows and reviewing results. Moving between these applications creates additional manual steps, while executing AI-generated actions without validation or approval can introduce risk.

Luna addresses this by providing a conversational interface for supported operations, connecting the user's intent to a defined execution path, and surfacing the outcome through a dedicated Work workspace.

## The solution

Luna separates ordinary conversation from operational requests. Its backend selects an AI provider for reasoning, retrieves relevant context where appropriate, routes supported requests to registered tools or external integrations, and applies validation and approval controls before sensitive actions.

A lead-generation campaign illustrates how this works: Luna takes a campaign request, previews its constraints, obtains explicit approval, submits the request to an external n8n workflow, and presents the verified result as a written summary and downloadable report. The external workflow handles business research and qualification; Luna coordinates the process and communicates the outcome.

## Core capabilities

| Capability | What it enables |
|---|---|
| Multi-provider AI | Cloud and optional local inference, with automatic or selected model routing. |
| Chat and Work interfaces | Separate conversational and operational experiences in a browser-based PWA. |
| Voice interaction | Local speech recognition and synthesis, push-to-talk and supported continuous conversations. |
| Persistent context | Conversation history and relevant memory across sessions, with tested correction and deletion paths. |
| Registered tool execution | Structured request validation, task routing and constrained tool actions. |
| Work productivity | Conversational task and financial-record creation/update, visible widget refresh and persisted records. |
| Workflow orchestration | Approved lead campaign submission, progress, verified written outcome and Excel report delivery. |
| Connected services | Selected n8n workflow reads, Gmail reads and approved Calendar operations. |
| Human-in-the-loop controls | Action previews, approval/cancellation, authentication, emergency stop and controlled recovery. |

Capabilities are described within the paths exercised in development and owner acceptance; coverage varies by feature.

## Interface and capabilities showcase

### Conversational AI

A dedicated conversational interface for general AI assistance, persistent context, and natural-language interaction.

![Luna Chat Interface](luna-chat-interface.png)

### Voice interaction

Local speech recognition and speech synthesis enable voice-based interaction across Chat and Work modes.

<p align="center">
  <img src="luna-voice-interface-chat.png" width="65%" alt="Luna Chat Voice Interface">
  <img src="luna-voice-interface-work.png" width="30%" alt="Luna Work Voice Interface">
</p>

### Multi-provider AI and specialist orchestration

Luna supports multiple AI providers and registered specialist agents for task-specific assistance.

- Groq
- Google Gemini
- Ollama
- 17 registered specialist agents
- Automatic and manual provider selection

<p align="center">
  <img src="luna-model-selection.png" width="48%" alt="AI Provider Selection">
  <img src="luna-live-agents.png" width="48%" alt="Registered Specialist Agents">
</p>

## Technical stack

| Layer | Technologies |
|---|---|
| Backend | Python, HTTP/JSON, background workers |
| Frontend | HTML, CSS, JavaScript, Progressive Web App |
| AI inference | Groq, Google Gemini, Ollama (optional local inference) |
| Routing | Capability-aware provider selection, context budgeting, specialist collaboration and usage telemetry |
| Speech | Whisper.cpp, Kokoro |
| Context and records | SQLite, Mem0; archived vector-memory configuration using Qdrant |
| Automation | n8n, HTTP/webhooks, structured request/result validation |
| Integrations | Google OAuth (Gmail/Calendar), local knowledge bridge (Obsidian; full end-to-end validation pending) |
| Security | Authenticated sessions, Windows credential protection, scoped approvals, permission checks, emergency stop, recovery |

The model inventory depends on the installed environment. Luna is not presented as a fully offline system; cloud providers and external services are used for configured operations.

## System architecture

```mermaid
flowchart TD
    U["User: text or voice"] --> UI["Browser / PWA<br/>Chat + Work"]
    UI --> API["Authenticated Python backend"]
    API --> R["Intent, model and task orchestration"]
    MEM["Persistent context<br/>SQLite + Mem0"] <--> R
    UI --> STT["Whisper.cpp<br/>Speech recognition"]
    STT --> API
    API --> TTS["Kokoro<br/>Speech synthesis"]
    TTS --> UI
    R <--> AI["Groq · Gemini · Ollama"]
    R --> SAFE["Validation, approvals<br/>and safety controls"]
    SAFE --> TOOL["Registered tools / adapters"]
    TOOL --> PROD["Local productivity<br/>and knowledge tools"]
    TOOL --> EXT["Configured integrations"]
    TOOL --> N["External n8n workflow"]
    N --> RES["Verified workflow outcome"]
    RES --> UI
    R --> UI
```

The diagram is a logical component overview, not a deployment or network configuration.

## Workflow integration: AI lead generation and qualification

**Objective:** make a prospect research workflow accessible through a controlled natural-language request.

Example:

> Generate business leads for AI automation services, targeting digital marketing agencies in New York, United States. Maximum 10 leads, minimum score 70, require a published business email, and do not contact anyone.

1. Luna recognizes the request and validates its campaign parameters.
2. It restates the scope and waits for explicit approval.
3. Once approved, Luna submits the campaign to an external n8n workflow and reports progress.
4. The workflow discovers and researches businesses, evaluates qualification evidence, separates candidates that require manual review, and returns structured outcomes.
5. Luna verifies the terminal outcome and presents a written result in the originating Work conversation with a downloadable Excel report in the demonstrated lead-specific integration.

The external workflow performs the research; Luna handles coordination, approval, status and delivery. The requested lead count is a maximum, not a promise. Zero qualified leads and manual review are valid outcomes. The case study does not involve cold outreach or automatically contacting prospects.

### Campaign execution result

The following example demonstrates an approval-controlled lead generation campaign, structured result delivery, qualification reporting, and downloadable Excel output.

<p align="center">
  <img src="luna-campaign-result.png" width="75%" alt="Luna Lead Generation Campaign Result">
</p>

The campaign researched 27 businesses and identified 5 qualified prospects. Uncertain candidates were retained for further review rather than automatically qualified. No prospects were contacted.

## Practical use cases

- **Sales research:** initiate approved prospect research and review a structured campaign report.
- **Operational productivity:** create/update tasks and review local payment/revenue records through natural language.
- **Connected assistants:** retrieve bounded workflow, inbox or calendar information without switching tools.
- **Knowledge and advisory work:** retrieve relevant context, request specialist assistance, and work through text or voice.

## 🎬 Video Demonstration

Watch Luna's core capabilities, including conversational AI, voice interaction, model selection, coding assistance, productivity management, and n8n workflow orchestration.

[![Luna Video Demonstration](https://img.youtube.com/vi/j3o-n6v4zq4/maxresdefault.jpg)](https://youtu.be/j3o-n6v4zq4)

*Click the thumbnail to watch the demonstration.*

## Testing and validation

- 87 Python regression passes and five fingerprint-matched browser passes.
- 40 targeted passes for the repaired Work Mode specialist-voice routing.
- Owner dashboard acceptance of 15/15 checklist items.
- Live productivity creation/update, database readback and persistence after restart.
- Owner-accepted physical voice, audio, security, recovery and authenticated remote access.

These are recorded results from separate, overlapping runs and must not be added together as a single test total or system-wide pass rate. Two exhaustive historical QA rounds were superseded by focused acceptance. A subsequent lead-specific extension recorded additional regression checks and owner acceptance of background execution, written completion and Excel delivery, with a documented long-running campaign recovery.

## Current status and limitations

Luna is a functional privately operated project, not a commercial release or a multi-user platform. This case study reflects the available source snapshots, documented acceptance and recent Work console demonstration through December 2026.

The latest full private runtime source was not independently audited against the live installation. Native OS attachment transfer, live desktop vision and some outbound integration paths require additional validation. General-purpose n8n lifecycle management is outside the demonstrated scope. Model availability and latency depend on the configured hardware and providers. No enterprise uptime, lead output guarantee, independent penetration test or performance benchmark is claimed.

## Future improvements

- Expand targeted outbound integration validation using designated test fixtures.
- Improve and validate native attachment input and controlled screen-vision flows.
- Broaden sustained workload, provider failure, cancellation and recovery testing.
- Refine automation lifecycle support beyond the demonstrated lead-specific workflow.

## Security and intellectual property

Luna's source code, proprietary prompts, private configurations, credentials, workflow definitions, personal data and internal infrastructure details are not included in this repository. Screenshots and examples are intended to be sanitized and disclose only necessary technical behavior.

This repository is a documentation-only technical case study. It does not grant permission to reproduce or redistribute the private implementation.

## Author

**Justine Daniel Cabawatan**  
AI & Workflow Automation Specialist  
GitHub: [Daenyel13](https://github.com/Daenyel13)

Focus: AI-assisted workflow orchestration, practical business automation, controlled tool execution and reliable operational interfaces.
