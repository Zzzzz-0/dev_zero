# NewEyes AI — Team & Harness Engineering Layer v0.1

# OpenClaw-Native Company: AI-Driven Team Operations

---

## I. Core Thesis

**The company IS the harness. The harness IS the company.**

Traditional companies have an org chart that coordinates through meetings, Slack, and project management tools. An OpenClaw-native company replaces this coordination layer with an AI intelligence hub — OpenClaw becomes the brain that sees all signals, synthesizes intelligence, dispatches work, measures results, and learns.

This is not a metaphor. OpenClaw literally:
- Ingests every product metric, community signal, and market datapoint
- Generates hypotheses and experiment designs
- Creates task specifications and dispatches them to team members via Feishu
- Receives execution results and measures outcomes
- Learns from every cycle and optimizes the next one

**Harness engineering** — the discipline of building the scaffolding that turns a foundation model into a useful agent — is applied here at the company level. The same architectural patterns that make OpenClaw an effective personal intelligence (routing, tools, memory, orchestration, human-in-the-loop) are extended to make it an effective company intelligence.

---

## II. The Harness Engineering Paradigm

### What is Harness Engineering?

Harness engineering is the recognition that **the value lives in the scaffolding, not just the model.** A foundation model (Claude, Gemini) is an engine. The harness is the car — the system prompts, tool definitions, memory architecture, orchestration logic, error handling, and human-in-the-loop patterns that turn raw intelligence into reliable outcomes.

Anthropic's own work demonstrates three eras of this discipline:

1. **Prompt Engineering (2022-2024)**: Crafting the right words for single-turn LLM calls
2. **Context Engineering (2025)**: Curating the optimal set of tokens during inference — "what configuration of context is most likely to generate the desired behavior?"
3. **Harness Engineering (2026)**: Designing the entire environment — constraints, tools, feedback loops, verification systems, and session management — that guides AI agents to produce reliable outputs

Their most powerful harness pattern is the **Three-Agent Architecture** (GAN-style):
- **Planner**: Expands minimal user input into comprehensive specifications
- **Generator**: Implements features iteratively in "sprints" with version control
- **Evaluator**: Independent quality assessment with hard thresholds — failure returns work to generator with detailed feedback

The key discovery: **"When asked to evaluate work they've produced, agents tend to respond by confidently praising the work — even when quality is obviously mediocre."** Separating generation from evaluation creates genuine friction that drives iteration toward quality. This applies directly to company operations — the team that builds a feature should NOT be the sole judge of its success. OpenClaw serves as the independent evaluator.

Anthropic's work also establishes:
- **Claude Code** as a harness that turns Claude into a software engineer — file tools, bash, git, planning modes, permissions
- **Agent SDK** as a harness-building toolkit — MCP servers, tool orchestration, session management, streaming
- **The Orchestrator-Workers pattern** as the core of team coordination — central AI decomposes work dynamically, delegates to specialized workers (human or AI), synthesizes results
- **Progressive Disclosure** for context efficiency — metadata first, core instructions on demand, deep reference only when needed
- **File System as Coordination Backbone** — in building a C compiler with 16 parallel Claudes, agents coordinated through shared files and git, not real-time messaging

The cardinal rule: **"Add complexity only when it demonstrably improves outcomes."** Optimize single operations first. Then workflows. Then multi-agent. Only escalate when simpler approaches fall short.

### Harness Engineering Principles Applied to Company Operations

| Principle | Product Application (exists) | Company Application (NEW) |
|-----------|------------------------------|---------------------------|
| **Tool Use** | MCP servers (Memory, Cards) give OpenClaw hands | Feishu MCP gives OpenClaw the ability to dispatch tasks to humans |
| **Routing** | 4-phase classification routes user tasks to right executor | Signal classification routes company decisions to right team |
| **Memory** | World Model stores user observations | Company Model stores metrics, experiments, learnings |
| **Orchestration** | Cron/Heartbeat schedule user-facing tasks | Company Loops schedule product/content/growth cycles |
| **Human-in-the-Loop** | User confirms AI actions via interactive cards | Team members execute AI-dispatched tasks via Feishu |
| **Evolution** | Skills improve from user session data | Processes improve from business outcome data |
| **Streaming** | CardOps stream results to mobile app | Task status streams from Feishu back to OpenClaw |

---

## III. Architecture: The Dual-Surface Model

OpenClaw already serves users through four product surfaces (Eye, Session, Home, World). The harness layer adds a fifth surface: **Ops** — the company operations surface.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         OpenClaw (NanoClaw)                               │
│                          THE SINGLE BRAIN                                 │
│                                                                           │
│  ┌─────────────────────────────────┐  ┌─────────────────────────────────┐│
│  │   USER SURFACE (exists)          │  │   OPS SURFACE (NEW)             ││
│  │                                   │  │                                 ││
│  │   Eye → Session → Home → World   │  │   Signals → Intelligence →     ││
│  │                                   │  │   Dispatch → Measurement       ││
│  │   Perception → Action →          │  │                                 ││
│  │   Memory → Social                │  │   Product Loop                  ││
│  │                                   │  │   Content Loop                  ││
│  │   Tools: Memory MCP, Card MCP    │  │   Distribution Loop             ││
│  │   Dispatch: Redis → Mobile App   │  │                                 ││
│  │                                   │  │   Tools: Feishu MCP, Analytics ││
│  │                                   │  │   Dispatch: Feishu → Team      ││
│  └─────────────────────────────────┘  └─────────────────────────────────┘│
│                                                                           │
│  Shared Infrastructure:                                                   │
│  · 4-Phase Router · Agent SDK · Redis PubSub · pgvector · GCS           │
│  · Cron Scheduler · Pattern Analyzer · Evolution Engine                  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

Both surfaces share the SAME brain, the SAME routing, the SAME execution engines. The Ops surface is NOT a separate system — it is a new set of skills, tools, and channels on the existing NanoClaw architecture.

---

## IV. The OpenClaw Company Hub

### Signal Ingestion Layer

OpenClaw continuously ingests signals from four sources (matching the product doc's company hub inputs):

```
┌─────────────────────────────────────────────────────────────┐
│                  OpenClaw Company Hub                         │
│                                                               │
│   ┌────────────┐ ┌───────────┐ ┌────────────┐ ┌────────────┐ │
│   │ Product    │ │ Community │ │ Market     │ │ User       │ │
│   │ Usage      │ │ Feedback  │ │ Signals    │ │ Research   │ │
│   │            │ │           │ │            │ │            │ │
│   │ · Sessions │ │ · World   │ │ · Compet-  │ │ · Inter-   │ │
│   │ · Use case │ │   posts   │ │   itors    │ │   views    │ │
│   │   frequency│ │ · Absorb  │ │ · Industry │ │ · Surveys  │ │
│   │ · Failure  │ │ · Support │ │   trends   │ │ · Behavior │ │
│   │   rate     │ │   tickets │ │ · Tech     │ │   analysis │ │
│   │ · Retent.  │ │ · Feature │ │   advances │ │ · Churn    │ │
│   │ · A/B data │ │   requests│ │ · App Store│ │   reasons  │ │
│   │ · Adoption │ │ · NPS     │ │   reviews  │ │ · Personas │ │
│   └─────┬──────┘ └─────┬─────┘ └─────┬──────┘ └─────┬──────┘ │
│         │              │             │               │        │
│         └──────────────┴─────────────┴───────────────┘        │
│                             ▼                                  │
│              ┌──────────────────────────┐                      │
│              │   Intelligence Synthesis  │                      │
│              │   (Pattern Analyzer +     │                      │
│              │    Agent SDK reasoning)   │                      │
│              └────────────┬─────────────┘                      │
│                           │                                    │
│            ┌──────────────┼──────────────┐                     │
│            ▼              ▼              ▼                      │
│   ┌─────────────┐ ┌─────────────┐ ┌──────────────┐            │
│   │  Product    │ │  Content    │ │ Distribution │            │
│   │  Loop       │ │  Loop       │ │ Loop         │            │
│   └─────────────┘ └─────────────┘ └──────────────┘            │
│            │              │              │                      │
│            └──────────────┼──────────────┘                     │
│                           ▼                                    │
│              ┌──────────────────────────┐                      │
│              │   Feishu Dispatch Layer   │                      │
│              │   (Task → Team → Result)  │                      │
│              └──────────────────────────┘                      │
│                           │                                    │
│                    Measurement & Learning                       │
│                   (feeds back into Signals)                     │
│                                                                │
└─────────────────────────────────────────────────────────────────┘
```

### Intelligence Synthesis

The Company Hub's synthesis engine extends NanoClaw's existing Pattern Analyzer:

**Statistical Pre-Processing (TypeScript, same engine):**
- Product metric aggregation (sessions, retention, feature adoption)
- A/B test statistical significance calculation
- Content performance clustering
- Channel ROI computation
- Temporal trend detection (weekly, monthly cycles)

**LLM Synthesis (Agent SDK, standard/heavy tier):**
- Cross-signal pattern detection ("Session count is up 30% but retention is flat — users are trying but not sticking. The onboarding may be the issue.")
- Hypothesis generation ("Users who see the Jarvis HUD within 5 seconds have 3x higher D7 retention. Hypothesis: speed up HUD initialization.")
- Experiment design ("A/B test: current HUD at 2s vs optimized at 0.5s. Success metric: D7 retention. Sample size: 5000 per arm. Duration: 14 days.")
- Content strategy recommendation ("The 'Snap→Done receipt' use case drives 40% of new installs. Double down with 3 new ad variants targeting finance professionals.")

### Use Case Discovery Pipeline

As the user base grows, new use cases emerge organically. OpenClaw monitors:
- Which types of Sessions are created most frequently
- Which new visual→action patterns appear that weren't anticipated
- Which public Sessions on World generate the highest trust signals
- What users are attempting that the product can't yet handle (failure analysis)

This creates a continuous discovery pipeline: community behavior reveals new product opportunities → Product team builds for them → Content team creates content around them → cycle repeats.

---

## V. The Three Company Loops

### Loop 1: Product Iteration (Feature Loop)

```
Usage Data → Pattern Detection → Feature Hypothesis → A/B Test Design
    → DISPATCH(Product Team via Feishu) → Implementation → Ship
    → A/B Measurement → Winner Declaration → Loop
```

**OpenClaw's role in this loop:**

1. **Signal Detection**: OpenClaw's Pattern Analyzer runs on product metrics with the same 2-stage pipeline (statistical + LLM) it uses for user behavior. But instead of detecting "user wakes up at 7am," it detects "users who snap receipts abandon 60% of the time when OCR takes > 3s."

2. **Hypothesis Generation**: Agent SDK (heavy tier, Claude Opus) synthesizes signals into prioritized hypotheses with expected impact estimates.

3. **A/B Test Design**: For each hypothesis, OpenClaw generates:
   - Test variant specifications
   - Success metric definitions
   - Required sample size calculations
   - Duration estimates
   - Rollback criteria

4. **Dispatch**: Via Feishu, OpenClaw sends structured task cards to the Product team:
   ```
   📋 FEATURE TASK: Optimize Receipt OCR Latency

   Hypothesis: Reducing OCR from 3s to <1s will increase
   receipt session completion from 40% to 70%

   Spec: [Link to generated spec document]
   Priority: P1 (affects 30% of daily sessions)
   Deadline: 2026-04-05
   A/B Config: [attached]

   [Accept] [Discuss] [Reject with Reason]
   ```

5. **Measurement**: OpenClaw monitors the A/B test results, calculates statistical significance, and declares winners.

6. **Learning**: Outcomes feed back into the Company Model. OpenClaw learns which hypotheses were correct, which metrics are leading indicators, and how to improve its predictions.

**Cycle time target: 1 week** per Feature → Measure cycle.

### Loop 2: Content Creation (Content Loop)

```
Feature Ship + Use Case Discovery → Content Brief → Variant Generation
    → DISPATCH(Content Team via Feishu) → Human Polish → Publish
    → Performance Measurement → Optimize → Loop
```

**OpenClaw's role in this loop:**

1. **Content Brief Generation**: Every feature ship and every use case discovery automatically generates a content brief:
   - Key message hierarchy (thesis → expansion → tagline → action → provocative)
   - Target audience segments
   - Recommended formats (short video, carousel, blog, comparison)
   - Reference materials (existing user Sessions that demonstrate the feature)

2. **Variant Generation**: OpenClaw generates multiple content variants at scale:
   - 5-10 ad copy variations per use case
   - Video script drafts with shot lists
   - Social post drafts (platform-adapted)
   - Blog/article outlines

3. **Dispatch**: Content briefs + AI-generated drafts sent to Content team via Feishu:
   ```
   🎨 CONTENT BRIEF: "Snap→Done Receipt" Ad Refresh

   Context: Receipt OCR now <1s (shipped Monday).
   This is our #1 acquisition use case.

   AI-generated drafts:
   · 3 short-form video scripts [attached]
   · 5 ad copy variants [attached]
   · 2 social post drafts [attached]

   Your job: Polish, art-direct, add brand voice.
   Deadline: 2026-04-08

   [Accept] [Request More Variants] [Discuss Direction]
   ```

4. **Performance Testing**: Published content enters A/B testing across channels. OpenClaw tracks CTR, conversion, CPI, and downstream retention.

5. **Learning**: OpenClaw builds a Content Model — which messaging angles, visual styles, and formats perform best for which audiences. This improves variant generation over time.

**Core messaging hierarchy for all content:**

| Layer | Copy | Use |
|---|---|---|
| **Thesis** | Visual Intelligence = Personal Intelligence with Eyes | Category definition. Press, keynotes. |
| **Expansion** | The first AI that sees your life and runs it | Pitch decks, investor narrative, long-form PR |
| **Brand** | Your AI with Eyes | Brand campaigns, social, App Store |
| **Product** | We gave your AI eyes. It creates. It handles. It remembers. | Product marketing, launch videos |
| **Action** | Snap it. Get it done. | Performance ads, onboarding |
| **Provocative** | Camera is the new keyboard. Don't type, video call. | Viral hooks, short-form PR |
| **Specific** | See-to-Ship. | Feature marketing |

### Loop 3: Distribution & Growth (Growth Loop)

```
Content Ready → Channel Strategy → Budget Allocation → Campaign Launch
    → DISPATCH(Growth Team via Feishu) → Execution → Performance Data
    → Optimize → Loop
```

**OpenClaw's role in this loop:**

1. **Channel Strategy**: Based on content type and target audience, OpenClaw recommends channel mix:
   - Short-form video ads → TikTok, Instagram Reels, YouTube Shorts
   - Comparison content → Search ads, Reddit, Twitter
   - Creator content → World platform, influencer partnerships
   - Thought leadership → Tech press, founder blog, podcasts

2. **Budget Allocation**: Real-time optimization based on performance signals:
   - CPI (cost per install) by channel and creative
   - LTV predictions by acquisition source
   - ROAS (return on ad spend) by campaign
   - Budget shifts automated within guardrails, manual approval for large changes

3. **Dispatch**: Channel execution plans sent to Growth team via Feishu:
   ```
   📊 DISTRIBUTION PLAN: Week of 2026-04-07

   Budget: $X
   Allocation:
   · TikTok (40%) — 3 new creatives, targeting 18-35
   · Instagram (25%) — carousel + story ads
   · Search (20%) — branded + category terms
   · Reddit (15%) — r/productivity, r/AI communities

   New creatives ready: [links]
   A/B test configs: [attached]

   [Approve & Launch] [Adjust Budget] [Discuss]
   ```

4. **Performance Monitoring**: OpenClaw monitors campaign performance in real time. Anomaly detection triggers alerts:
   ```
   ⚠️ ALERT: TikTok CPI spiked 3x in last 2 hours
   Likely cause: Creative fatigue on variant A
   Recommendation: Pause variant A, increase spend on variant C

   [Auto-Optimize] [Manual Review] [Ignore]
   ```

5. **Learning**: Channel performance data feeds back into the Company Model, improving future channel strategy and budget allocation.

---

## VI. Marketing Channels — Detailed Strategy

### PR & Thought Leadership
- **Category creation narrative**: "Visual Intelligence" as the new AI category — we define it, we own it
- Founder story + vision pieces — "Why we built the first AI with eyes"
- Technical thought leadership — agent architecture, visual AI, social intelligence governance
- Launch moments tied to product milestones — each major feature = press opportunity

### Performance Marketing
- Short-form video ads demonstrating Snap→Done moments (3-second value demonstrations)
- Before/after comparisons (showing old multi-app workflow vs. one snap)
- User-generated content from See→Create use cases
- Retargeting based on use case interest signals

### Community Growth
- World itself is a growth channel — high-quality public Sessions attract users who want the same capabilities
- Power user programs — early access to features for users who contribute the most valuable trajectories
- Creator programs — highlighting the best See→Create outputs
- Referral mechanics tied to social currency on World

### The A/B Testing Engine

OpenClaw drives massive parallel A/B testing across the entire content pipeline:

- **Feature iteration**: Multiple versions of the same feature ship simultaneously; usage data determines the winner
- **Content creation**: Multiple ad variants, copy approaches, and visual styles generated and tested in parallel
- **Distribution optimization**: Budget and channel allocation adjusted in real time based on performance signals

The loop: Feature Iteration → Content Creation → Distribution → Measurement → Feature Iteration.

---

## VII. Feishu Integration Architecture

### Why Feishu

Feishu (飞书/Lark) is the nervous system that connects OpenClaw's brain to the human team. It was chosen because:
- **Official CLI** (`@larksuite/cli`) with 200+ commands across 11 business domains
- **Official MCP server** (`@larksuiteoapi/lark-mcp`) — plugs directly into NanoClaw's MCP infrastructure
- **Task API v2** with bidirectional event subscription — OpenClaw dispatches, gets notified on completion
- **Interactive message cards** with callback buttons — enables structured human responses
- **WebSocket event delivery** — real-time, no polling needed
- Chinese-native platform — matches team language and workflow

### Technical Integration

#### Feishu MCP Server (new MCP alongside Memory + Cards)

```
NanoClaw MCP Servers:
├── Memory MCP (stdio) ← exists — pgvector fact store
├── Card MCP (in-process) ← exists — streaming UI cards
└── Feishu MCP (stdio) ← NEW — team task dispatch
```

The Feishu MCP server exposes these tools to Agent SDK sessions:

```typescript
// Task dispatch
feishu_create_task(title, description, assignee, deadline, priority)
feishu_update_task(taskId, updates)
feishu_complete_task(taskId)
feishu_list_tasks(filter)

// Messaging
feishu_send_message(recipientId, content, msgType)
feishu_send_card(recipientId, cardTemplate, data, callbackConfig)

// Status
feishu_get_task_status(taskId)
feishu_list_pending_tasks(assignee)
```

#### Dispatch Protocol

```
OpenClaw Intelligence Synthesis
    ↓ (Agent SDK generates task spec)
Feishu MCP: feishu_create_task() + feishu_send_card()
    ↓ (Feishu Bot API)
Team member receives interactive card in Feishu
    ↓ (Button callback / task completion event)
Feishu WebSocket → NanoClaw event handler
    ↓ (vi:harness:feishu Redis channel)
OpenClaw processes result, updates Company Model
    ↓ (Next dispatch or loop closure)
```

#### Interactive Card Templates

**Task Dispatch Card:**
```json
{
  "header": { "title": "📋 {task_type}: {title}" },
  "elements": [
    { "tag": "markdown", "content": "{context + spec}" },
    { "tag": "markdown", "content": "**Priority:** {priority} | **Deadline:** {deadline}" },
    { "tag": "action", "actions": [
      { "tag": "button", "text": "Accept", "value": "accept" },
      { "tag": "button", "text": "Discuss", "value": "discuss" },
      { "tag": "button", "text": "Reject", "value": "reject" }
    ]}
  ]
}
```

**Status Update Card:**
```json
{
  "header": { "title": "📊 Loop Status: {loop_name}" },
  "elements": [
    { "tag": "markdown", "content": "{metrics_summary}" },
    { "tag": "markdown", "content": "{recommendations}" },
    { "tag": "action", "actions": [
      { "tag": "button", "text": "Approve", "value": "approve" },
      { "tag": "button", "text": "Adjust", "value": "adjust" }
    ]}
  ]
}
```

**Alert Card:**
```json
{
  "header": { "title": "⚠️ ALERT: {alert_type}" },
  "elements": [
    { "tag": "markdown", "content": "{situation + analysis}" },
    { "tag": "markdown", "content": "**Recommendation:** {action}" },
    { "tag": "action", "actions": [
      { "tag": "button", "text": "Auto-Fix", "value": "auto_fix" },
      { "tag": "button", "text": "Manual Review", "value": "manual" },
      { "tag": "button", "text": "Ignore", "value": "ignore" }
    ]}
  ]
}
```

#### Event Handling

**Feishu → OpenClaw events:**
- `task.task.updated_v1` with `obj_type=5` → task completed by team member
- Card callback → team member clicked Accept/Reject/Discuss
- Message received → team member replied with context or questions

**OpenClaw → Feishu actions:**
- Create task with assignee → team member sees in Feishu Tasks
- Send interactive card → team member sees in Feishu chat
- Send file/document → team member receives spec, design, or data

**Critical constraint:** Feishu only fires events for tasks created by the OpenClaw app. All task dispatch MUST go through OpenClaw's Feishu MCP, never created manually.

#### Day-One Quick Start: `@larksuite/cli`

Before building the full MCP integration, the harness layer can operate via the official CLI:

```bash
# Install
npm install -g @larksuite/cli

# Authenticate (interactive TUI)
lark-cli auth login

# Dispatch a task to a team member
lark-cli task +create \
  --title "Optimize Receipt OCR Latency" \
  --description "Hypothesis: Reducing OCR from 3s to <1s increases completion 40%→70%" \
  --assignee pm@company.com \
  --due "2026-04-05"

# Send an interactive card to a group
lark-cli messenger +send \
  --chat "Product Team" \
  --type interactive \
  --file ./cards/feature-task.json

# Check task status
lark-cli task +query --assignee engineer@company.com --status todo

# List all pending tasks across the team
lark-cli task +list --status todo --format table
```

This enables immediate use: OpenClaw executes `lark-cli` commands via bash tool as a bootstrap, then migrates to the full Feishu MCP server for production.

#### Authentication Setup

```
1. Create Feishu app at open.feishu.cn
2. Enable Bot capability
3. Add scopes: task:task:write, im:message:send_as_bot, task:task (events)
4. Configure WebSocket event subscription
5. Store credentials in NanoClaw env:
   FEISHU_APP_ID=xxx
   FEISHU_APP_SECRET=xxx
6. Register Feishu MCP server in NanoClaw startup
```

### New Redis Channels

| Channel | Type | Direction | Purpose |
|---------|------|-----------|---------|
| `vi:harness:product` | Stream | Internal | Product loop signals & decisions |
| `vi:harness:content` | Stream | Internal | Content pipeline signals |
| `vi:harness:growth` | Stream | Internal | Distribution signals |
| `vi:harness:feishu` | PubSub | Bidirectional | Feishu dispatch & callbacks |
| `vi:harness:metrics` | Stream | Internal | Business metric ingestion |
| `vi:harness:alerts` | PubSub | Internal | Anomaly detection alerts |

### New ExecRequest Source

```typescript
interface ExecRequest {
  // ... existing fields ...
  source?: 'user' | 'heartbeat' | 'cron' | 'evolution' | 'harness';
  harnessLoop?: 'product' | 'content' | 'growth';
  harnessContext?: {
    metrics?: Record<string, number>;
    hypothesis?: string;
    experiment?: string;
    previousResults?: unknown;
  };
}
```

---

## VIII. Team Structure — The OpenClaw-Native Organization

The company does not operate as traditional departments. Every team function flows through OpenClaw as a central orchestrator.

### Organizational Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                       OpenClaw Company Hub                            │
│                                                                       │
│   Signal Ingestion → Intelligence Synthesis → Loop Dispatch           │
│                                                                       │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │                    Feishu Dispatch Layer                      │    │
│   └──────┬──────────────┬──────────────┬──────────────┬─────────┘    │
│          │              │              │              │               │
│          ▼              ▼              ▼              ▼               │
│   ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐       │
│   │  Product   │ │  Content   │ │  Growth    │ │  Trust &   │       │
│   │  Team      │ │  Team      │ │  Team      │ │  Safety    │       │
│   └────────────┘ └────────────┘ └────────────┘ └────────────┘       │
│          │              │              │              │               │
│          └──────────────┴──────────────┴──────────────┘               │
│                              │                                        │
│                    Measurement & Learning                              │
│                   (feeds back into Signals)                            │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### Product Team — Feature Iteration Loop

**Owns:** The four product surfaces (Eye, Session, Home, World)

**Receives from OpenClaw:**
- Prioritized insights (which use cases are growing, where users fail, what new patterns are emerging)
- Feature hypothesis with expected impact estimates
- A/B test configurations (variants, metrics, sample sizes, duration)
- Winner declarations with evidence

**Returns to OpenClaw:**
- Implementation status updates
- Technical feasibility assessments
- Ship confirmations
- Post-ship metric observations

**OpenClaw-mediated workflow:**
```
OpenClaw detects signal → generates hypothesis → designs A/B test
    → Feishu: Product Task Card to PM
    → PM accepts/adjusts → Feishu: Implementation Task to Engineer
    → Engineer ships → OpenClaw measures → declares winner
    → Feishu: Results Summary to Product Team
```

### Content Team — Content Creation Loop

**Receives from OpenClaw:**
- Content briefs for new features and discovered use cases
- AI-generated content drafts (copy variants, video scripts, social posts)
- Performance data on existing content (what's working, what to double down on)
- Target audience insights

**Returns to OpenClaw:**
- Polished, brand-approved content assets
- Creative direction decisions
- Quality-gated approvals

**OpenClaw-mediated workflow:**
```
OpenClaw generates content brief + AI drafts
    → Feishu: Content Brief Card to Content Lead
    → Content Lead assigns to creator
    → Creator polishes → submits via Feishu
    → OpenClaw distributes for A/B testing
    → Feishu: Performance Report to Content Team
```

### Growth Team — Distribution Loop

**Owns:** All channels — PR, performance marketing, community, organic

**Receives from OpenClaw:**
- Content variants ready for distribution
- Channel strategy recommendations with budget allocation
- Real-time performance alerts and optimization suggestions
- Competitor movement alerts

**Returns to OpenClaw:**
- Campaign launch confirmations
- Channel performance data (if not auto-ingested)
- Qualitative market observations

**OpenClaw-mediated workflow:**
```
OpenClaw generates distribution plan + budget allocation
    → Feishu: Distribution Plan Card to Growth Lead
    → Growth Lead approves/adjusts → launches campaigns
    → OpenClaw monitors performance in real time
    → Feishu: Alert Card if anomaly detected
    → Growth Lead responds → OpenClaw auto-optimizes
```

### Trust & Safety Team — Governance Loop

**Owns:** World governance — review pipelines, trust scoring, escalation procedures

**Receives from OpenClaw:**
- Content flagged by automated review pipeline
- Trust score anomalies
- Escalation cases requiring human judgment

**Returns to OpenClaw:**
- Moderation decisions
- Policy clarifications
- False positive/negative feedback for model improvement

### The GAN Pattern in Company Operations

Applying Anthropic's Three-Agent Architecture to each company loop:

| Role | Product Loop | Content Loop | Growth Loop |
|------|-------------|--------------|-------------|
| **Planner** | OpenClaw generates hypothesis + A/B test spec | OpenClaw generates content brief + variants | OpenClaw generates channel strategy + budget |
| **Generator** | Product Team implements feature | Content Team polishes and produces | Growth Team executes campaigns |
| **Evaluator** | OpenClaw measures A/B results with hard thresholds | OpenClaw measures content performance (CTR, CPI) | OpenClaw measures channel ROI, LTV |

The critical insight: **team members are generators, OpenClaw is both planner AND evaluator.** This separation ensures that the quality bar is held by data, not by the team's self-assessment. A feature that doesn't move retention gets flagged regardless of how much effort went into it. Content that doesn't convert gets replaced regardless of how creative it is.

This is not punishment — it is feedback. The evaluator's job is to create genuine friction that drives the whole system toward quality.

---

## IX. The Tight Loop — Why This Wins

The key organizational insight: **Feature Iteration, Content Creation, and Distribution are not sequential departments — they are one continuous loop.**

```
Feature ships → immediately captured as content asset (demo video, use case story, ad)
    → content distributed across channels
    → distribution data reveals what resonates
    → resonance signals feed back into product prioritization
    → next feature ships
```

OpenClaw sits at the center of this loop, ensuring that:
- No insight is lost
- No signal is ignored
- Every cycle produces learning
- The entire system compounds

**Cycle time target: One full Feature → Content → Distribution → Learning cycle per week.** The company that learns fastest wins.

### The Compounding Advantage

```
Week 1: OpenClaw has baseline data. Hypotheses are broad. Content is generic.
Week 4: Pattern Analyzer detects first non-obvious patterns. Hypotheses sharpen.
Week 12: Company Model has enough history for prediction. Content variants are targeted.
Week 26: OpenClaw predicts which features will drive retention before they ship.
         Content generation matches brand voice without human editing.
         Channel allocation is near-optimal.
Week 52: The company operates at a tempo that is physically impossible without
         AI orchestration. Every decision is data-informed. Every cycle learns.
```

This is Moat 7 — **organizational velocity that compounds over time.** A competitor cannot replicate this by hiring more people or spending more money. They need to build their own intelligence hub, populate it with a year of data, and train it on their specific context. By then, we are another year ahead.

---

## X. Company Model — The Ops World Model

Just as each user has a Personal World Model, the company has a Company Model — OpenClaw's accumulated understanding of the business.

### What the Company Model Captures

| Domain | Signals | Predictions |
|--------|---------|-------------|
| **Product** | Feature adoption curves, failure modes, retention drivers | Which features will move retention, which are noise |
| **Content** | Copy performance by angle/format/audience, brand voice patterns | Which content variants will perform, optimal messaging per segment |
| **Growth** | Channel ROI, CPI trends, LTV by source, seasonal patterns | Optimal budget allocation, emerging channels, audience saturation |
| **Users** | Aggregate behavior patterns, use case evolution, churn signals | Which user segments to prioritize, which use cases to build next |
| **Market** | Competitor features, pricing moves, category trends | Where competitors will move, market timing windows |

### Storage Architecture

Extends the existing 5-layer cognitive architecture:

```
Company Model Storage:
├── pgvector (semantic) — Insight embeddings, hypothesis history
├── Redis (working) — Current experiment state, real-time metrics
├── PostgreSQL (structured) — A/B test results, campaign data, task history
├── GCS (archive) — Historical reports, content assets, decision logs
└── Feishu Docs (human-readable) — Strategy documents, meeting notes
```

### Learning Mechanisms

Same patterns as the Personal World Model, applied at company scale:

- **Consolidation**: Merging fragmented signals into coherent insights
- **Pattern extraction**: Surfacing non-obvious correlations between product, content, and growth signals
- **Prediction calibration**: Testing past predictions against reality and adjusting
- **Process evolution**: Like the skill Evolution Engine, but for company processes — which dispatch formats get faster responses, which task structures get better results

---

## XI. Implementation Roadmap

### Phase 1: Foundation (Week 1-2)
- [ ] Set up Feishu app with Bot capability + required scopes
- [ ] Implement Feishu MCP server (create task, send message, send card)
- [ ] Add WebSocket event subscription handler
- [ ] Register `vi:harness:*` Redis channels
- [ ] Create harness source type in ExecRequest
- [ ] Build basic interactive card templates (task dispatch, status, alert)

### Phase 2: Product Loop (Week 3-4)
- [ ] Connect product metrics pipeline to OpenClaw signal ingestion
- [ ] Build Product Loop skill: signal → hypothesis → A/B design → dispatch
- [ ] Implement A/B test configuration and measurement framework
- [ ] Wire Feishu dispatch for product tasks
- [ ] Build winner declaration logic with statistical significance

### Phase 3: Content Loop (Week 5-6)
- [ ] Build Content Brief generation skill
- [ ] Implement content variant generation (copy, scripts, social posts)
- [ ] Wire Feishu dispatch for content tasks
- [ ] Connect content performance metrics to measurement
- [ ] Build Content Model for learning

### Phase 4: Growth Loop (Week 7-8)
- [ ] Build distribution strategy generation skill
- [ ] Implement budget allocation optimization
- [ ] Wire Feishu dispatch for growth tasks
- [ ] Build real-time performance monitoring with anomaly detection
- [ ] Connect channel performance to Company Model

### Phase 5: Integration & Learning (Week 9-10)
- [ ] Close the full Feature → Content → Distribution → Learning loop
- [ ] Implement Company Model with cross-loop pattern detection
- [ ] Build process evolution (optimize dispatch formats, task structures)
- [ ] Weekly cycle cadence automation
- [ ] Dashboard for human oversight of all three loops

---

## XII. Guardrails & Human Authority

OpenClaw orchestrates but does not rule. Human authority is preserved through:

### Decision Boundaries

| Decision Type | OpenClaw Authority | Human Authority |
|---------------|-------------------|-----------------|
| Signal detection | Full — OpenClaw sees everything | Review — humans spot-check |
| Hypothesis generation | Full — OpenClaw proposes | Approve — humans validate |
| A/B test design | Full — OpenClaw designs | Approve — humans sign off |
| Content draft generation | Full — AI generates | Polish & Approve — humans refine |
| Budget allocation (< threshold) | Auto-optimize within guardrails | Set guardrails |
| Budget allocation (> threshold) | Propose | Approve |
| Feature shipping | Propose timing | Decide |
| Brand voice | Draft | Final say |
| Trust & Safety escalation | Flag | Judge |

### The Cardinal Rule

**OpenClaw dispatches. Humans decide.** Every Feishu card has an Accept/Discuss/Reject option. No automated action is taken on high-stakes decisions without human confirmation. OpenClaw can auto-optimize within pre-set guardrails (e.g., shift 10% of budget between channels), but large moves require human approval.

### Transparency

Every OpenClaw decision includes:
- **What**: The action or recommendation
- **Why**: The data and reasoning behind it
- **Confidence**: How certain OpenClaw is
- **Alternatives**: What other options were considered
- **Risk**: What could go wrong

This makes OpenClaw auditable. The team can always understand why a decision was made and override it.

---

## XIII. Success Metrics

### Loop Health Metrics

| Metric | Target | Measures |
|--------|--------|----------|
| **Product Loop Cycle Time** | < 7 days | Feature hypothesis → shipped → measured |
| **Content Loop Cycle Time** | < 3 days | Brief → polished content → distributed |
| **Growth Loop Cycle Time** | < 1 day | Content → campaign → first performance data |
| **Hypothesis Accuracy** | > 40% | % of hypotheses confirmed by A/B tests |
| **Task Acceptance Rate** | > 80% | % of OpenClaw-dispatched tasks accepted by team |
| **Auto-Optimization ROI** | > 1.5x | ROI of auto-optimized vs manually allocated budget |

### Company-Level Metrics

| Metric | Target |
|--------|--------|
| **Weekly Learning Cycles** | ≥ 1 full loop per week |
| **Signal-to-Action Time** | < 24 hours from signal to dispatched task |
| **Decision Quality Score** | Measured by outcome of OpenClaw recommendations vs human overrides |
| **Team Satisfaction** | > 4/5 on "OpenClaw helps me work better" |

---

## XIV. Why This Is a Moat

1. **Data Compound Effect**: Every week of operation makes the Company Model smarter. A competitor starting from scratch is 52 weeks behind after year one.

2. **Speed of Iteration**: One full product-content-distribution cycle per week. Traditional companies do this monthly. We learn 4x faster.

3. **Intelligence Integration**: Product, content, and growth are not separate functions — they are one loop. Cross-function insights that take weeks of meetings in traditional orgs happen automatically.

4. **Human Amplification**: OpenClaw doesn't replace the team — it amplifies them. Each team member operates at 3-5x capacity because OpenClaw handles signal detection, hypothesis generation, variant creation, and measurement. Humans focus on judgment, creativity, and quality.

5. **Organizational Knowledge Persistence**: When a team member leaves, their contribution to the Company Model stays. The intelligence is in the system, not just in people's heads.

This is the OpenClaw-native company. The brain sees everything. The nervous system reaches everyone. The loops never stop learning.
