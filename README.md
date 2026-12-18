# claude-skills

Skills for Claude Code, packaged as plugins.

## Install

In Claude Code:

```
/plugin marketplace add mihajloS/claude-skills
/plugin install pr-reviewer-artefact@mihajlo-skills
```

Start a new session after installing. To get later changes, run `/plugin marketplace update mihajlo-skills`.

## Plugins

| Plugin | What it does | Needs |
|---|---|---|
| `pr-reviewer-artefact` | Builds a claude.ai artifact that explains one pull request to its reviewer: what is new, what changed, what stays the same, and how big the work is. | The `claude-artifacts` connector |

Ask for it in words ("make a reviewer page for this PR") or call `/pr-reviewer-artefact:pr-reviewer-artefact`.
