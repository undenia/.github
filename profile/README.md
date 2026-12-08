## Undenia: the flight recorder for AI agents

AI agents now run commands, edit code and call tools on real machines. When
something goes wrong, their own logs are not evidence: an agent can omit,
rewrite or delete them.

**Undenia records what agents actually do, from outside their reach, and turns
it into evidence that nobody can rewrite**: not the agent, not your
administrators, not us.

- **Captured at the execution layer**: processes, files and network from the
  operating system (eBPF on Linux, ETW on Windows, Endpoint Security on macOS),
  model and MCP tool calls from a gateway.
- **Tamper-evident**: every event is hash-chained and signed by the sensor;
  checkpoints are anchored to public timestamping services.
- **Verifiable by anyone**: an offline verifier, open source, with no account and
  no trust in us.
- **Agent-agnostic**: Claude Code, Codex, Cursor or your own agents, on Linux,
  Windows, macOS, Docker and Kubernetes.

### Repositories

| Repository | What it holds |
| --- | --- |
| [`undenia`](https://github.com/undenia/undenia) | Evidence format specification, sensors, gateway, verifier, SDKs, community server, documentation |
| [`rules`](https://github.com/undenia/rules) | Community detection rules for risky agent behaviour |
| [`helm-charts`](https://github.com/undenia/helm-charts) | Helm charts to run Undenia on Kubernetes |

### Get involved

- Read the [contributing guide](https://github.com/undenia/undenia/blob/main/CONTRIBUTING.md).
  Every commit is signed off under the [Developer Certificate of Origin](https://developercertificate.org/); no CLA.
- Ask questions in [Discussions](https://github.com/undenia/undenia/discussions).
- Report vulnerabilities privately, never in public issues: see our
  [security policy](https://github.com/undenia/.github/blob/main/SECURITY.md).

Open source under the [Apache License 2.0](https://github.com/undenia/undenia/blob/main/LICENSE).
Website: [undenia.com](https://undenia.com) · Contact: contact@undenia.com
