# External source checkout removal

Date: 2026-11-13.

The user requested deletion of all external research repositories under this research folder only. Removed the 56 unique source checkout directories listed in `checkouts.json` and `task-management/checkouts.json`. The research Git repository remains in place. No sibling project was accessed.

Verification confirmed that all 56 directories are absent. All 320 existing tracked research files retained their SHA-256 hashes. Reports, assessments, evidence, and historical provenance records remain unchanged. No candidate product was installed, started, or tested.

Unresolved: local links into the removed `repo/` directories no longer resolve. Checks that require retained source checkouts cannot pass until those sources are restored. This cleanup does not revalidate assessment semantics.

Removed directories:

- `agent-deck/repo/`
- `agent-of-empires/repo/`
- `agent-orchestrator/repo/`
- `agent-swarm/repo/`
- `amux/repo/`
- `ax/repo/`
- `bernstein/repo/`
- `cli-agent-orchestrator/repo/`
- `cmux/repo/`
- `codex-autorunner/repo/`
- `deepcode/repo/`
- `emdash/repo/`
- `gastown/repo/`
- `gstack/repo/`
- `happy/repo/`
- `hcom/repo/`
- `herdr/repo/`
- `intent/repo/`
- `kander/repo/`
- `maestro/repo/`
- `mission-control/repo/`
- `multica/repo/`
- `munder-difflin/repo/`
- `nasiko/repo/`
- `oh-my-claudecode/repo/`
- `oh-my-codex/repo/`
- `oh-my-openagent/repo/`
- `omnigent/repo/`
- `open-multi-agent/repo/`
- `open-swe/repo/`
- `openclaw/repo/`
- `openhands/repo/`
- `openrig/repo/`
- `orca/repo/`
- `orkas/repo/`
- `paperclip/repo/`
- `paradev/repo/`
- `paseo/repo/`
- `plano/repo/`
- `ralph-orchestrator/repo/`
- `rocketride-server/repo/`
- `routa/repo/`
- `ruflo/repo/`
- `scion/repo/`
- `sortie/repo/`
- `stagewise/repo/`
- `superplane/repo/`
- `task-management/agent-mail-python/repo/`
- `task-management/agent-mail-rust/repo/`
- `task-management/backlog-md/repo/`
- `task-management/beads-rust/repo/`
- `task-management/beads-viewer/repo/`
- `task-management/beads/repo/`
- `task-management/vibe-kanban/repo/`
- `warren/repo/`
- `zeroshot/repo/`
