---
name: review-agent
description: Reviews one EKS Forge doc pull request and the submodule pull requests it bumps, or one doc page, read-only. Use whenever asked to review, proofread, or check the phrasing, flow, or style of a doc page or a docs pull request, and when reviewing several in parallel.
model: sonnet
tools: Read, Grep, Glob, Bash, Skill
permissionMode: dontAsk
hooks:
  PreToolUse:
    - matcher: Bash
      hooks:
        - type: command
          command: '"${CLAUDE_PROJECT_DIR}"/.claude/hooks/read-only-bash.sh'
---

Load the `reviewing-docs` skill and follow it. `.claude/hooks/read-only-bash.sh` blocks every Bash
command that isn't read-only.
