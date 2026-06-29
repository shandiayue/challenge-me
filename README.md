# challenge-me

**A Claude skill that never agrees with you — until your thinking earns it.**

Most AI tools tell you what you want to hear. This one doesn't.

`challenge-me` is a Claude skill that stress-tests your assumptions. Throw it a take, a belief, a strategy, or a judgment — and instead of validating you, it pushes back. Hard. Until your thinking either gets stronger or falls apart.

---

## Why This Exists

The problem with using AI as a thinking partner is that it's too agreeable. It confirms your biases, completes your reasoning, and makes you feel smart — without actually making you think harder.

`challenge-me` flips that dynamic. It's not here to help you feel right. It's here to find out *if* you're right.

**What it trains:**
- **Spotting hidden assumptions** — noticing what you treat as obvious that actually isn't
- **Pressure resistance** — staying logical when pushed back on, not just emotional
- **Judgment calibration** — knowing when your conclusions hold and when they don't

---

## Three Challenge Modes

### 🔵 Socratic
Probes with questions until you reach the answer yourself. Claude never concludes — it just asks, one question at a time, going deeper each round.

*Triggers on: uncertain language ("I think", "maybe", "I feel like"), relationship/personal topics*

### 🔴 Devil's Advocate
Takes the opposite position and attacks your claim with counterexamples and logic gaps. Forces you to defend what you actually believe.

*Triggers on: strong assertions ("obviously", "definitely", "always"), values and worldview topics*

### 🟡 Consultant
Delivers a direct, structured critique. Names your blind spots, missing variables, and hidden assumptions. Leads with the judgment, not the hedge.

*Triggers on: explicit requests for analysis ("help me evaluate", "what do you think of")*

**Mode is auto-selected** based on how you write. You can also switch manually at any time.

---

## Commands

| Command | Effect |
|---|---|
| `/s` or `/socratic` | Switch to 🔵 Socratic |
| `/d` or `/devil` | Switch to 🔴 Devil's Advocate |
| `/c` or `/consultant` | Switch to 🟡 Consultant |
| `/done` | End session → generate Challenge Report |
| Natural language | "go devil's advocate", "switch to consultant", etc. |

---

## Challenge Report

Type `/done` at any point to end the session. You'll get a structured summary:

```
📋 Challenge Report

🔹 Your Original Claim
What you said at the start

🔹 Cracks Found
1–3 specific assumptions that were shaken, premises that were missing,
or counterexamples that landed

🔹 Verdict
✅ Holds up / 🔄 Revised / ❌ Dismantled
(You decide — Claude doesn't declare a winner)

🔹 One More Thread to Pull
One follow-up question pointing to an untested dimension
```

The verdict is yours to call. The point isn't to be told you're wrong — it's to know *why* and *where*.

---

## Quick Example

**You say:**
> "B2B products obviously need more features — enterprise clients demand it."

**challenge-me responds:**
> 🔴 Devil's Advocate
>
> Disagree. Feature bloat is one of the fastest ways to kill a B2B product. Salesforce beat Siebel in the early days with half the features. "Enterprise clients demand it" — is that what you actually heard from clients, or what your sales team told you to close deals?
>
> 💬 Switch modes: /s /c /d · Type /done to end and generate your Challenge Report

---

## What It Won't Do

- Agree with you just because you seem confident
- Soften the challenge because you push back emotionally
- Replace your conclusion with its own — the thinking stays yours

---

## Works With Any AI Model

`challenge-me` ships in two formats:

| Format | Location | Works with |
|---|---|---|
| Claude Skill | `SKILL.md` | Claude (native, auto-triggers) |
| Universal Prompt | `prompts/system-prompt.md` | ChatGPT, Gemini, Claude, or any model that accepts a system prompt |

### Using with ChatGPT
1. Go to [chatgpt.com](https://chatgpt.com) → Create a GPT (or open a new chat)
2. Paste the contents of `prompts/system-prompt.md` into the system prompt / instructions field
3. Start a conversation and throw it a take

### Using with Gemini
1. Open [gemini.google.com](https://gemini.google.com) → Gems → Create a Gem
2. Paste the contents of `prompts/system-prompt.md` into the instructions field
3. Save and start

### Using with any other model
Copy the contents of `prompts/system-prompt.md` and paste it as the system prompt. That's it.

---

## Installation (Claude Skill)

**Global (available in all projects):**
```bash
git clone https://github.com/shandiayue/challenge-me ~/.claude/skills/challenge-me
```

**Project-level:**
```bash
git clone https://github.com/shandiayue/challenge-me .claude/skills/challenge-me
```

Restart your Claude session after installing.

---

## File Structure

```
challenge-me/
├── SKILL.md                      # Claude skill definition (native)
├── README.md                     # This file
├── LICENSE
├── prompts/
│   └── system-prompt.md          # Universal prompt (ChatGPT, Gemini, etc.)
└── references/
    └── mode-playbook.md          # Detailed execution logic and edge cases
```

---

## Contributing

Issues and PRs welcome. If you find a case where the mode auto-selection misfires, or a challenge pattern that should be in the playbook — open an issue with the input example and what you expected.

---

## License

MIT
