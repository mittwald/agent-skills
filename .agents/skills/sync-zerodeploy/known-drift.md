# Known zerodeploy drift

Upstream capabilities of the `zerodeploy` CLI plugin and `mittwald/zerodeploy-action`
that were deliberately **not** documented in the `mittwald-zerodeploy` skill. The
`sync-zerodeploy` skill skips the entries listed here. See its §5 for how this file
is maintained.

| Component | Flag, input or behavior | Reason | Date |
|---|---|---|---|
| action | `repo-subpath` input | The skill treats monorepos as an escalation case (pitfalls #3, `when-to-escalate.md`); documenting subpath deploys would contradict that stance | 2026-12-03 |
| action | `node-version`, `mittwald-cli-version`, `zerodeploy-plugin-version` inputs | v2.2.0 docs: "typically only used for development and testing purposes"; nothing the skill's agent needs to act on | 2026-12-03 |
| action | `service-name` and `url` outputs | The skill derives the service name from its naming rules and reads the URL from the deploy flags or job log; using the outputs does not change the flow | 2026-12-03 |
| plugin | `--build-only` flag | The skill's flow always deploys a service after building; build-only is not a step the agent performs | 2026-12-03 |
| plugin | `--quiet` flag | Output parsing is covered via exit code plus "Completed: Process completed successfully"; the flag is not part of the recommended flow | 2026-12-03 |
| plugin | `--token` flag | Authentication uses `mw login token`; the flag's own help warns that tokens passed this way may end up in shell history | 2026-12-03 |
| plugin | 63-character service-name truncation; reserved service name `project-registry` | Edge cases; the command's runtime error messages are self-explanatory | 2026-12-03 |
| action | `env-file` input | The skill documents the automatic `.env` pickup and the `env` input, which cover the agent's flow; listing arbitrary env files is mostly a monorepo concern that the skill treats as an escalation case | 2026-12-08 |
| action | `wait-timeout` input | Default (600s) matches the CLI's `--wait-timeout`, which the skill already documents; the skill does not treat a deploy timeout as a failure mode to fix | 2026-12-08 |
