# Test: weekly-skill-review (Codex in VS Code)

**Prompt (implicit trigger, no $ mention):**
> It's the end of the week. Review these notes and pick one practice focus:
> 1. Retro: refactoring lab done, 8 pytest tests passed. Risk: unbounded retries hide failures.
> 2. Error: 401 AuthenticationError, my script loaded a stale API key from somewhere I didn't expect.
> 3. Error: pasted backticks into zsh and got stuck at bquote>.
> 4. Retro: Sample JSON row failed grading because the files weren't mentioned in lab_proof.md.

**Output:**

## Inputs used
- Refactoring lab retro
- Stale API key error
- zsh bquote> error
- Sample JSON grading retro

## Themes
1. Hidden state caused surprises: stale credentials and an unfinished backtick quote.
2. Make failure visible: unbounded retries can hide errors.
3. Make evidence complete: the proof file omitted the sample files.

## Next week's practice focus (one)
- Focus: Make execution context and completion evidence explicit.
- Why this one: Each note points to something important being hidden or left implicit: which key was loaded, how the shell parsed a command, whether retries failed, or which files supported the work.

## How I'll practice
1. Before running a script, check where its credentials come from and make retries bounded.
2. Before pasting a command into zsh, scan for unmatched backticks or quotes.
3. Before submitting lab work, check that lab_proof.md names every relevant file.

## Parked for later
- Treat these as separate deep dives only if they recur: retry policy design, credential loading, and shell quoting.
