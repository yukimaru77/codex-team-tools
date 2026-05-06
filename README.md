# codex-team-tools

Small helper scripts for Codex team orchestration across local, SSH, and container nodes.

## codex-team

`bin/codex-team` is installed on remote nodes by `codex team` during SSH bootstrap. It talks to the local team relay through the environment variables below:

- `CODEX_TEAM_RELAY_URL`
- `CODEX_TEAM_ID`
- `CODEX_TEAM_MEMBER` when the caller wants a default sender/member

Typical commands:

```bash
codex-team status
codex-team inbox engineering
codex-team message --from engineering lead "remote node is ready"
codex-team task list
codex-team task set 1 --status completed --result "done"
codex-team ownership list
```
