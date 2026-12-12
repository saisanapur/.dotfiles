# Resume: agent-config revamp (draft branch)

This branch holds work that's paused. `main` already has the global `AGENTS.md`, the four guides, the tool shims, and the removal of the old `sai-wip` skills.

## On this branch

1. **`dotfiles-sync`** (first commit). It fast-forwards the dotfiles and the AM KB, skips checkouts that are dirty or on another branch, and runs at most once an hour. It runs at shell start, from a Claude SessionStart hook on Ona, and on demand. It was tested on throwaway clones. Status: ready to review and merge to `main`. `AGENTS.md` on `main` already tells agents to run it.
2. **Loop skills** (paused at your request). These are `agents/skills/loop-deliver`, `loop-investigate` and `loop-pr-watch`, plus the `install.sh` block that links them into `~/.claude/skills` and `~/.cursor/skills`.

## Open threads

- `~/.agents/guides/autonomy.md` on `main` mentions `~/.agents/skills/loop-*`. Either merge the skills or drop that line.
- **Step 9 cleanup is still to do:**
  - Remove the empty `claude-plugins/` folder, plus the `sai-wip` and `sai-personal` entries in `claude/user-settings.json`.
  - Remove the `wip-skill-new` and `promote-skill` aliases from `shell/obsidian-aliases.sh`.
  - Delete or regenerate `claude/cheat-sheets/`, which still lists the removed skills.
  - Rewrite `README.md` for the new layout.
  - Decide whether the daily `.ai-dev` gsync upload still makes sense.
- After merging, run `install.sh` on the laptop. It links only the instruction files there, not app settings.
- The KB draft PR VantaInc/access-mgmt-knowledge-base#1325 (retiring the agent-loop proposal) needs your review.

## Decisions so far

- One tool-agnostic `AGENTS.md` (a map) plus guides that load on demand, installed at `~/.agents`.
- `epd-skills` for company processes when needed. The AM KB for team process. Personal skills only for real gaps.
- Reviews use the `code-review-and-quality` skill. PRs are sized by decisions and complexity, not line count.
- Tool settings are linked only on Ona. On the laptop, the Claude and Codex apps own them.
- Nothing is committed without your review in the session.
