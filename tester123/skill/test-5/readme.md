\# Plan \& Verify (`plan-and-verify`)



A reusable \[Agent Skill](https://agentskills.io) that prevents Claude from prematurely generating code, over-engineering solutions, or modifying files before confirming requirements.



\## What It Does

\* \*\*Prevents premature coding:\*\* Forces Claude to inspect existing files and ask clarifying questions before making edits.

\* \*\*Reduces bloat:\*\* Enforces minimal, surgical changes that respect existing codebase conventions.

\* \*\*Requires proof of work:\*\* Mandates running tests, linters, or builds before declaring a task complete.



\## Installation



\### Claude Code (Project-Level)

Copy the `plan-and-verify` folder into your repository's skills directory so your whole team gets it automatically:

```bash

mkdir -p .claude/skills/plan-and-verify

cp SKILL.md README.md .claude/skills/plan-and-verify/

```



\### Claude Code (Global / All Projects)

Install it in your user directory to use across every repository:

```bash

mkdir -p \~/.claude/skills/plan-and-verify

cp SKILL.md README.md \~/.claude/skills/plan-and-verify/

```



\### Claude.ai / Claude Desktop

1\. Compress the `plan-and-verify` folder into a `.zip` file.

2\. Open \*\*Settings → Capabilities\*\* and ensure \*\*Code Execution and File Creation\*\* is enabled.

3\. Go to \*\*Customize → Skills → Add → Upload Skill\*\* and select your `.zip` file.



\## Usage

\* \*\*Automatic:\*\* Claude automatically activates this skill when you ask for new features, refactors, or complex debugging.

\* \*\*Manual:\*\* Type `/plan-and-verify` before your prompt in Claude Code to force the workflow on any task.

\* \*\*Bypass:\*\* Add \*"skip planning"\* to your prompt if you want an immediate quick edit.



\## Customization Tips

\* Add your project's exact test/lint commands (e.g., `npm test`, `pytest`, `cargo check`) under \*\*Phase 3: Verification Loop\*\* in `SKILL.md`.

\* Keep `SKILL.md` under 500 lines to preserve context window efficiency.



