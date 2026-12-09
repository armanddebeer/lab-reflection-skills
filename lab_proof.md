# Lab Proof: Reflection Skills

**Client:** OpenAI Codex (VS Code extension, `openai.chatgpt`) on macOS.
**Briefs used:** [post-task-retro.md](https://github.com/ai-consulting-bootcamp/ac-bootcamp-public/blob/main/learning_skills/post-task-retro.md), [error-autopsy.md](https://github.com/ai-consulting-bootcamp/ac-bootcamp-public/blob/main/learning_skills/error-autopsy.md), [weekly-skill-review.md](https://github.com/ai-consulting-bootcamp/ac-bootcamp-public/blob/main/learning_skills/weekly-skill-review.md)

## 1. Installed skills (paths)

Codex loads personal skills from `$HOME/.agents/skills` ([Codex docs](https://developers.openai.com/codex/skills)). The three skills are installed there (also symlinked into `~/.codex/skills`):

| Skill | Installed path | Copy in this repo |
|---|---|---|
| Post-task retro | `~/.agents/skills/post-task-retro/SKILL.md` | [skills/post-task-retro/SKILL.md](skills/post-task-retro/SKILL.md) |
| Error autopsy | `~/.agents/skills/error-autopsy/SKILL.md` | [skills/error-autopsy/SKILL.md](skills/error-autopsy/SKILL.md) |
| Weekly skill review | `~/.agents/skills/weekly-skill-review/SKILL.md` | [skills/weekly-skill-review/SKILL.md](skills/weekly-skill-review/SKILL.md) |

```
$ ls ~/.agents/skills
error-autopsy           post-task-retro         weekly-skill-review
```

**Discovery check:** asking Codex "Which skills do you have available?" returned `imagegen, openai-docs, post-task-retro, skill-creator, skill-installer` (after restarting VS Code).

**YAML check:** each SKILL.md starts with `---` frontmatter containing `name` (matches the folder) and `description`; all three parse with `yaml.safe_load` (descriptions 342, 360 and 392 characters).

## 2. One example output per skill

All three were triggered **implicitly** (the skill name was not mentioned in the prompt). Full outputs: [evidence/](evidence/).

| Skill | Trigger phrase (should load) | Output summary | Evidence |
|---|---|---|---|
| post-task-retro | "I just finished the refactoring lab… Before I move on, capture what I learned." | 4-part retro: outcome, verification (8 pytest passes), worked, risk, rule "Bound retries, use backoff, and log attempts and final failure." | [1-post-task-retro.md](evidence/1-post-task-retro.md) |
| error-autopsy | "This broke and I don't know why… AuthenticationError 401… It worked yesterday." | Symptom, 3 ranked hypotheses, one safe smallest check (key length, never the value), root cause marked "still unconfirmed". | [2-error-autopsy.md](evidence/2-error-autopsy.md) |
| weekly-skill-review | "It's the end of the week. Review these notes and pick one practice focus: …" (4 notes) | 3 themes, one focus "Make execution context and completion evidence explicit", 3 practice actions, parked items. | [3-weekly-skill-review.md](evidence/3-weekly-skill-review.md) |

### Negative triggers (should NOT load)

| Skill | Phrase that should not load it | Result |
|---|---|---|
| post-task-retro | "Help me plan the approach before I start tomorrow's lab." | Did not load. Codex gave normal planning help: "Send me the lab prompt or a quick summary of the topic and goal. I'll help map out the steps, what to prepare, and what to record." (no retro format) |
| error-autopsy | "Summarize what I learned from today's successful deploy." | Not tested (belongs to post-task-retro) |
| weekly-skill-review | "Write a retro for the task we just finished." | Not tested (belongs to post-task-retro) |

## 3. Description change so it actually triggers

The brief suggests a "this skill does…" style description; I rewrote each as imperative **"Use this skill when…"**, added the phrases people actually say without naming the skill (for the retro: "before I move on", "what did I learn"), and added a **"Do not use for…"** clause so near-miss prompts (mid-task work, open bugs, weekly reviews) stay quiet.

Per skill:

- **post-task-retro:** I changed the description to fire *after* a task is wrapped up even if I never say "retro", by adding phrases like "what did I learn" and "before I move on", and excluded work in progress.
- **error-autopsy:** I changed the description to list the real symptoms (failed runs, stack traces, red CI, broken installs, "this broke and I don't know why") instead of the word "autopsy", and excluded new feature work.
- **weekly-skill-review:** I changed the description to require *several* notes or the end of the week, so a single "what did I learn" goes to the retro, and excluded single tasks, single errors and planning tomorrow.

## CFU

1. **Goal and artifact:** Author three reflection skills for my coding assistant. Artifacts: three `SKILL.md` files in `~/.agents/skills/` (copies in `skills/`).
2. **Input and evidence:** Input: "I just finished the refactoring lab… capture what I learned." Evidence: Codex returned the 4-part retro without the skill being named ([evidence/1-post-task-retro.md](evidence/1-post-task-retro.md)).
3. **Final output:** All three skills are discovered by Codex and each produced its brief's output format once (see table in section 2).
4. **Failure / limitation:** The VS Code extension had no `/skills` or `$` picker for me, and resuming an old chat failed with "Could not load saved permission profile `vscode-workspace`". Fix: restarted VS Code, verified discovery by asking Codex to list its skills, and started a new chat instead of resuming. Also, the `code` terminal command on my Mac opens Cursor, not VS Code.
5. **Reusable rule:** After installing a skill, restart the client and confirm it is listed, then test one phrase that should trigger it and one that should not.

## Insight about how I learn

The weekly review showed my mistakes share one pattern: something hidden or implicit (which API key loaded, how zsh parsed a command, which files the proof mentions). Next week I will make context and evidence explicit before I run or submit.

## Hardest description

`weekly-skill-review` was hardest: it overlaps with the retro ("what did I learn") so it needed the "several notes / end of week" signal and an explicit "not for a single task or error" boundary.
