# agent-proxyd

Approval-gated proxies for agents.

An agent asks for one action.
A person approves or denies it.
A proxy brokers only the needed credential, runs one command in one short-lived worker, returns bounded output, and writes an audit record.
The agent never sees a token or credential.

## Repositories

- [proxyd](https://github.com/agent-proxyd/proxyd) is the approval-gated command proxy suite. Its first service is `proxyd-cmd`. It is written in Rust and licensed under AGPL-3.0-or-later.
- [openbao-plugin-auth-approval](https://github.com/agent-proxyd/openbao-plugin-auth-approval) is an OpenBao auth plugin for human-in-the-loop approval of agent logins. It sends prompts through ntfy or a webhook. It is written in Go and licensed under MIT.

`proxyd` uses the OpenBao plugin as an optional approval provider.

## Status

Both repositories are alpha.
Each repository states its current limits.
Run `proxyd-cmd` only on a private mesh or LAN.
Never put it on the open web.

## Security

Do not open a public issue for a vulnerability.
Use GitHub private vulnerability reporting on the affected repository.
Read `SECURITY.md` in the repository before you deploy.

## Contributing

Read `AGENTS.md` and `CONTRIBUTING.md` in the repository before you change it.
External contributions to `proxyd` require the CLA in `CLA.md`.

## Maintainer

[@suorcd](https://github.com/suorcd)
