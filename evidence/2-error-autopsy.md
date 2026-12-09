# Test: error-autopsy (Codex in VS Code)

**Prompt (implicit trigger, no $ mention):**
> This broke and I don't know why. My script fails with: openai.AuthenticationError: Error code: 401 - Incorrect API key provided. It worked yesterday.

**Output:**

## Symptom
- **What failed:** Your script hit `openai.AuthenticationError` with HTTP 401.
- **Observable signal:** The API rejected the key it received. In the shell available to me, `OPENAI_API_KEY` is unset. I don't see your script or project files in this workspace.

## Hypotheses (ranked)
1. The script is loading a stale or revoked key from another source, such as a `.env` file, IDE setting, or secret manager.
2. The key value being passed is malformed or incomplete.
3. The key source changed since yesterday.

## Smallest check
Run this in the same terminal you use to start the script. It prints only whether the variable is set, its length, and whether it has surrounding whitespace - never the key:

```sh
python3 -c 'import os; k=os.getenv("OPENAI_API_KEY"); print("unset" if k is None else f"set, {len(k)} characters, surrounding whitespace={k != k.strip()}")'
```

If it says **unset**, check the script's credential source. If it says **set**, check whether that key was rotated or revoked. Don't paste the key here.

## Root cause
Still unconfirmed: the shell I checked has no `OPENAI_API_KEY`, but the 401 means your script sent a key from somewhere.

## Fix or next action
If the key is stale, replace it at the source your script actually uses. If you share the script's credential-loading lines and the command you use to run it, with secrets redacted, I can trace that source.
