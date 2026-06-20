---
name: ax-workflow-reconstructor
description: Reconstruct how shipped coding-agent work happened using local ax sessions, recall, and commit-adjacent graph queries.
---

# ax Workflow Reconstructor Copilot Skill

Use this skill when the user asks how a shipped change, artifact, PR, workflow, or incident fix happened and wants an evidence-backed reconstruction.

## Preconditions
- `ax` or `axctl` is installed.
- SurrealDB is running for ax.
- The relevant repository has indexed ax data.

If these are missing, say the ax evidence is unavailable. Do not invent session history.

## Procedure
1. Identify the artifact: commit SHA, branch, PR, incident, date range, project path, or session ID.
2. Run the narrowest relevant ax query:
   - `ax sessions here --days=14`
   - `ax sessions near <sha>`
   - `ax sessions around <date> --project=<path>`
   - `ax sessions show <id> --all`
   - `ax recall "<query>" --scope=here`
3. Build a timeline from session IDs, timestamps, commits, changed files, tool calls, skills, subagents, failures, repairs, and verification.
4. Separate confirmed facts from inference.
5. Mention stale or incomplete ingest data as a limitation.

## Deliverable
Return a short workflow reconstruction with artifact, evidence used, timeline, key decisions, verification, and open questions.
