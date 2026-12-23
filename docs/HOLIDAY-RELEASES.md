# Holiday release program

This file defines the release sequence for the PepeClaus open-source initiative. It is a plan, not a statement that these repositories or capabilities have already shipped.

## Release standard

A release is not considered shipped until it has:
- a public repository with a clear license and ownership;
- working software, research artifacts, or a usable dataset—not placeholder scaffolding;
- installation and reproduction instructions tested from a clean environment;
- automated tests or a documented evaluation protocol;
- a threat model and security boundaries where relevant;
- provenance for external sources, datasets, and dependencies;
- known limitations and a clear contribution path.

No release may require token ownership, a paid subscription, a mandatory hosted backend, or a single proprietary AI provider for its core use.

## Sequence

| No. | Project | Intended deliverable |
|---|---|---|
| 01 | CLAUS-0 | Local-first persistent intelligence core with searchable project memory, source provenance, export/import, and independent review. |
| 02 | OPEN-SWARM | Peer-to-peer node protocol, discovery, task exchange, and operator-controlled execution. |
| 03 | MODEL-LAB | Original architecture and training experiments with reproducible baselines and evaluation. |
| 04 | ADVERSARY-ATLAS | Structured, maintained security-tool and framework registry with capability, license, risk, provenance, and defensive-use metadata. |
| 05 | OPEN-SECURITY-LAB | Isolated, authorized AI red-team and defensive evaluation harnesses. |
| 06 | OPEN-OSINT | Public-source collection workflows with citations, timestamps, and provenance. |
| 07 | AGENT-VAULT | Versioned, inspectable, portable agent skills and workflow definitions. |
| 08 | REPRODUCE | Templates and tooling for independent reproduction of claims and experiments. |
| 09 | LOCAL-FIRST | Local model runtime and developer workflow utilities with replaceable backends. |
| 10 | SWARM-TRUST | Node identity, capability grants, revocation, audit logs, and trust boundaries. |
| 11 | OPEN-BENCH | Public benchmark suites and transparent evaluation reports. |
| 12 | PEPECLAUS-CORE | Shared schemas, compatibility standards, and cross-repository integration. |

## Release 01: CLAUS-0

The first technical repository should solve a recurring problem: useful project knowledge is fragmented across sessions, files, agents, and tools.

Initial acceptance criteria:
1. A local, durable knowledge store with documented schema.
2. Search and retrieval across imported project context.
3. Evidence records that preserve source, timestamp, and confidence/verification state.
4. A decision and experiment ledger that can be queried later.
5. Import, export, backup, and deletion controls.
6. A documented CLI and stable integration interface.
7. A review path that flags unsupported claims and links conclusions to evidence.
8. Tests and a clean-install reproduction guide.

The first release must be useful without a distributed swarm, hosted account, paid inference API, or proprietary model. Model adapters may improve optional reasoning features, but must not be confused with the local memory and evidence core.

## Security and research boundaries

The initiative studies the full security landscape, including offensive-security tooling and adversary methods, for legitimate research, authorized testing, and defense. High-risk testing must be isolated and explicitly authorized. Public registries should document capabilities, provenance, licenses, and risks; they must not become distribution channels for weaponized payloads or instructions for unauthorized compromise.

## Community review

Contributions are assessed on technical merit, reproducibility, provenance, licensing, privacy, and security impact. Token ownership, payment, and social reach do not grant review privileges or control over project direction.
