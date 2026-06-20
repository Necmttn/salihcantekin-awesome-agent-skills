# ax Workflow Reconstructor

## Purpose
Use this skill to reconstruct how a shipped change, PR, incident fix, or artifact happened using a local ax graph.

This skill is only valid when `ax` or `axctl` is installed, SurrealDB is running, and the relevant project has already been ingested by ax. If those prerequisites are missing, say that the ax evidence is unavailable and either stop or fall back to normal git and transcript investigation.

## Use Cases
- Post-merge retrospectives that need the real session and commit trail.
- Incident writeups that need to separate confirmed facts from inference.
- Workflow audits that compare tool calls, skills, subagents, and repair loops.

## Core Commands

```bash
ax sessions here --days=14
ax sessions near <sha>
ax sessions around <date> --project=<path>
ax sessions show <id> --all
ax recall "<query>" --scope=here
```

## Output
Produce an evidence-backed timeline with session IDs, commands used, commits, changed files, tool or skill activity, failures, repairs, and open questions.
