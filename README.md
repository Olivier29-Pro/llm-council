# Claude LLM Council
**English** | [Français](README.fr.md)
![LLM Council: 6 AI advisors around a table, with a Chairman](assets/LLM_Council_hero_table_v2_en.jpeg)

> Put your decisions before 6 AI advisors running in parallel. Anonymous peer review, actionable synthesis.

**LLM Council is a Claude skill that orchestrates 6 AI personas in a structured deliberation — with anonymized peer review and a final synthesis — to analyze a strategic decision from several angles before making the call.** Inspired by Andrej Karpathy's open-source framework (see [LLM Council](https://github.com/karpathy/llm-council)), it now exists in several variants, including a secure version developed by [Apsodia](https://www.apsodia.com/blog/skill-llm-council-claude) for professional use in companies.

## How it works, in short

Instead of trusting a single AI answer, the skill:

1. **Scans** your workspace (opt-in — CLAUDE.md, memory, project context)
2. **Reframes** your question as a neutral prompt
3. **Runs 6 advisors in parallel**, each with a distinct way of thinking
4. **Anonymizes** their answers, then runs a **cross peer review**
5. **Synthesizes** the final verdict through the Chairman

## Installation

### Claude Cowork (desktop)

The skill is **portable**: the same folder works on every Claude surface.

1. Open the **Claude Desktop** app (macOS / Windows / Linux) → **Cowork** tab
2. Sidebar → **Customize** → **Skills** → **+** → **Upload a skill**
3. Select the `.zip` of the `llm-council/` folder
4. The skill appears in the list, enabled by default

> **Note:** Cowork does not read the `~/.claude/skills/` directory — uploading through the UI is required (unlike Claude Code, which reads it natively).

### Claude Code (terminal)

```bash
# Option A: git clone
git clone https://github.com/your-repo/llm-council ~/.claude/skills/llm-council

# Option B: manual copy
mkdir -p ~/.claude/skills/llm-council
cp -r . ~/.claude/skills/llm-council/
```

Restart Claude Code.

### Claude.ai (web)

1. Settings → **Capabilities** → turn on *Code execution*
2. Customize → **Skills** → **+ Create skill** → *Upload a skill* → select the `.zip`
3. Turn the toggle on

## Usage

### Ready-to-copy prompt

```text
Run the LLM Council on this question: {{decision}}.
Context: {{context}}.
Constraints: {{constraints}}.
What I expect: an analysis from the 6 advisors, their peer review, and an actionable synthesis from the Chairman with a 72-hour plan.
```

> **Variables to fill in:**
> - `{{decision}}` — the question to submit
> - `{{context}}` — relevant details about your situation, your market, your constraints
> - `{{constraints}}` — budget, deadline, available resources

### Usage examples

**Good questions for the council:**

- *"Should I launch my offer at €97 or €497?"*
- *"I'm pivoting from a self-serve product to a managed service — is this the right time?"*
- *"My landing page converts at 2%. What's missing?"*
- *"I need to hire one senior or two juniors. Let the council decide."*
- *"My pricing: €49/month with a free tier, or €99/month without?"*

**Bad questions (the skill detects them and tells you):**

- *"What is the capital of France?"* → factual, only one answer
- *"Summarize this PDF for me"* → production task
- *"Write me a tweet"* → creation, not a decision

> **Simple rule:** if smart, well-informed people could genuinely disagree on the answer, it's a council question. Otherwise, just ask directly.

### Triggers

The skill activates on these phrases (followed by your question):

- `council this` · `run the council` · `pressure-test this`
- `stress-test this` · `war room this` · `debate this`
- FR: *« fais le council sur… »*, *« soumet ça au conseil »*

## How it works

![The LLM Council steps: framing, 6 advisors, anonymous peer review, verdict](assets/LLM_Council_workflow_en.jpeg)

```
Your question
      │
      ▼
┌─────────────┐
│   Framing   │  The skill reframes the question and asks up to 3
└──────┬──────┘  questions if key context is missing
       │
       ▼
┌─────────────────────────────────────────┐
│  6 advisors in parallel (Sonnet)        │
│  Contrarian · First Principles ·        │
│  Expansionist · Outsider · Executor ·   │
│  Long Game Thinker                      │
└────────────────────┬────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────┐
│  Anonymization + Peer review (6 agents) │
│  Each advisor reviews the other 5       │
│  without knowing who wrote what         │
└────────────────────┬────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────┐
│  Chairman (Opus) — Final verdict        │
│  Agreement / disagreement / blind       │
│  spots / recommendation + 72 h action   │
└─────────────────────────────────────────┘
```

13 sub-agents, ~5 minutes, a single model family (Claude).

## The 6 advisors

| Advisor | Role |
|---|---|
| **The Contrarian** | Looks for the flaw. Assumes you're wrong and builds the strongest case against your hypothesis. |
| **The First Principles Thinker** | Starts from scratch. Ignores the immediate context and rebuilds the question from its foundations. |
| **The Expansionist** | Looks for the upside. Assumes you haven't seen the full size of the opportunity. |
| **The Outsider** | Fresh eyes. Doesn't know your industry — asks the naive questions that are often the most relevant. |
| **The Executor** | What do you do Monday morning? Doesn't theorize. Turns the deliberation into an action plan within 72 hours. |
| **The Long Game Thinker** | 6–24 month horizon. Looks for second-order effects: what seems neutral today becomes costly (or valuable) six months from now. |

## Output

| Artifact | Format | Use |
|---|---|---|
| Chairman's verdict | Inline in the conversation | Immediate reading |
| Visual report | `council-report-[timestamp].html` | Sharing, archiving |
| Full transcript | `council-transcript-[timestamp].md` | Audit, review |

> **Apsodia note:** in the enterprise version, artifacts are generated inline by default. File export is opt-in.

## Skill structure

```
llm-council/
├── SKILL.md                                # Main prompt (loaded by Claude)
├── CHANGELOG.md                            # History of changes and other adjustments to the skill
├── README.md                               # This file (default, EN)
├── README.fr.md                            # French version
├── assets/
│   ├── LLM Council_hero table_v2.jpeg      # Header image, FR version
│   ├── LLM_Council_workflow.jpeg           # Workflow diagram, FR version
│   ├── LLM Council_hero table_v2_en.jpeg   # Header image, EN version
│   └── LLM_Council_workflow_en.jpeg        # Workflow diagram, EN version
└── references/
    ├── advisors.md                         # Identities + instructions for the 6 advisors
    ├── reviewer.md                         # Peer review instructions
    ├── chairman.md                         # Structure of the final verdict
    ├── anonymization.md                    # Shuffle algorithm
    └── example.md                          # Full example
```

## Constraints & limits

- **What it's for**: strategic decisions with stakes, real trade-offs, multi-option questions.
- **What it's not for**: simple factual questions, trivial yes/no, production tasks.
- **Cost**: 13 LLM calls per run (~5 min). The token cost filter (Apsodia version) caps the injected context.
- **Privacy**: the skill reads `CLAUDE.md` and project memory to build context. Check their contents before using it in a sensitive context.

## Versions

| Version | Author | Distinctive feature |
|---|---|---|
| Original | Andrej Karpathy | Multi-model (GPT, Gemini, Claude, Grok), Python script |
| Claude skill | Ole Lehmann / tenfoldmarc | 5 personas on a single model, native sub-agents |
| Enterprise | Apsodia | File opt-in, inline artifacts, cost filter |
| Enterprise — structured Claude skill | Olivier Lhemann ([www.olivierlhemann.fr](https://www.olivierlhemann.fr)) | Derivative: `references/` split, versioning, README, example, test — added an extra advisor and a new tension. |