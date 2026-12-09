# Test: post-task-retro (Codex in VS Code)

**Installed check** - asked Codex "Which skills do you have available?":
- imagegen
- openai-docs
- post-task-retro
- skill-creator
- skill-installer

**Prompt (implicit trigger, no $ mention):**
> I just finished the refactoring lab. I added a retry wrapper with exponential backoff and logging, and all 8 pytest tests passed. Before I move on, capture what I learned.

**Output:**

## Outcome
- What I finished: Added a retry wrapper with exponential backoff and logging.
- How I verified it: All 8 pytest tests passed.

## What I Learned
- Worked: A wrapper can keep retry behavior reusable and make attempts visible in logs.
- Risk or mistake: Retries can delay or obscure persistent failures if they aren't bounded.
- Reusable rule: Bound retries, use backoff, and log attempts and final failure.
