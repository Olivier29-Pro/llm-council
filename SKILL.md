---
name: llm-council
version: 2.0.0
description: "Run any question, idea, or decision through a council of 6 AI advisors who independently analyze it, peer-review each other anonymously, and synthesize a final verdict. Based on Karpathy's LLM Council methodology. MANDATORY TRIGGERS: 'council this', 'run the council', 'war room this', 'pressure-test this', 'stress-test this', 'debate this'. STRONG TRIGGERS (use when combined with a real decision or tradeoff): 'should I X or Y', 'which option', 'what would you do', 'is this the right move', 'validate this', 'get multiple perspectives', 'I can't decide', 'I'm torn between'. Do NOT trigger on simple yes/no questions, factual lookups, or casual 'should I' without a meaningful tradeoff (e.g. 'should I use markdown' is not a council question). DO trigger when the user presents a genuine decision with stakes, multiple options, and context that suggests they want it pressure-tested from multiple angles."
---

# LLM Council

Orchestrate 6 independent AI advisors, an anonymous peer review, and a chairman synthesis to pressure-test a strategic decision from multiple angles.

## When to run

The council is for questions where being wrong is expensive.

**Good:** genuine decisions with stakes, multiple options, real trade-offs.
**Bad:** factual lookups, creation tasks, yes/no with one right answer.

If the question is too vague, ask ONE clarifying question, then proceed.

## The flow

### Step 1 — Frame the question

1. **Ask about context (opt-in).** Ask: *« Voulez-vous que je scanne votre workspace pour enrichir le contexte (CLAUDE.md, mémoire, fichiers projet) ? »* If yes → proceed to scan. If no → use only what's in the user's prompt.
2. **Scan workspace (if opted in).** Use `Glob` + `Read` to find relevant files: `CLAUDE.md`, `memory/` folder, referenced files, recent council transcripts. Max 30 seconds.
3. **Respect the token budget.** Cap total injected context (workspace files + user message) at **8 000 tokens** (configurable via `CLAUDE.md` or user instruction). If exceeded, prioritize the most relevant files and note which were excluded in the transcript.
4. **Reframe** the user's question + enriched context into a neutral prompt. Include: core decision, key context, what's at stake. No opinion, no steering.
5. Save the framed question for the transcript.

### Step 2 — Convene the council

Read `references/advisors.md` for identities and prompt template.

Spawn **all 6 advisors in parallel** as sub-agents. Each gets: their identity, the framed question, and the instruction to lean fully into their angle (no hedging). Response: 150-300 words each.

### Step 3 — Peer review

Read `references/anonymization.md` for the shuffle algorithm, then `references/reviewer.md` for the reviewer prompt.

Anonymize responses as A-F (randomized mapping). Spawn **6 reviewer sub-agents in parallel**. Each sees all 6 anonymized responses and answers 3 questions (strongest, biggest blind spot, what all missed). Max 200 words per review.

### Step 4 — Chairman synthesis

Read `references/chairman.md` for the verdict structure and prompt template.

De-anonymize. Spawn **1 chairman sub-agent** with: the framed question, all 6 advisor responses (named), and all 6 peer reviews. The chairman produces the final verdict.

### Step 5 — Output (inline by default)

Produce the chairman's verdict **inline in the conversation**. This is the default behavior.

If the user explicitly requests a file export (or opted in to workspace context in Step 1), additionally generate:
- `council-report-[timestamp].html` — self-contained visual report (white bg, system sans-serif, collapsible advisor sections, agreement/disagreement visual, footer with timestamp). Open the file after generating.
- `council-transcript-[timestamp].md` — full transcript: original question, framed question, all 6 advisor responses, all 6 peer reviews (with anonymization mapping revealed), chairman's full synthesis.

### Step 6 — Confirm

Summarize what was produced (verdict inline, files if exported) and ask if the user wants to re-run with modifications.
After the verdict, offer one concrete next action the user can delegate to you (draft text, write the fix, etc.).

## Output

**Default (inline):**
- Verdict du Chairman affiché dans la conversation

**Avec export (opt-in) :**
```
council-report-[timestamp].html    # rapport visuel
council-transcript-[timestamp].md  # transcript complet (audit)
```

## Important notes

- **Always spawn all 6 advisors in parallel.** Sequential spawning wastes time and bleeds context.
- **Always anonymize for peer review.** Reviewers must evaluate on merit, not on knowing which advisor wrote what.
- **The chairman can disagree with the majority.** If the dissenter's reasoning is strongest, the chairman sides with them and explains why.
- **Don't council trivial questions.** If there's one right answer, just answer it.
- **Inline first.** The verdict in conversation is the primary output. Files are supplementary.

## Example

See `references/example.md` for a full worked example.   