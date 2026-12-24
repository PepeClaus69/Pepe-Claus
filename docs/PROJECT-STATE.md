# PepeClaus Project State Ledger

**Snapshot date:** 2026-12-24 UTC (updated after continuity audit)  
**Canonical umbrella repository:** https://github.com/PepeClaus69/Pepe-Claus  
**Continuity standard:** [CONTINUITY-PROTOCOL.md](CONTINUITY-PROTOCOL.md)

This ledger separates live repository evidence from roadmap intent. It is a dated snapshot; re-check GitHub before relying on it in a later session.

## Initiative constraints

- Public, independently cloneable and runnable open-source work.
- No token holding, paid subscription, mandatory hosted backend, or single proprietary AI provider for core functionality.
- Local-first operation, reproducibility, provenance, explicit security boundaries, and honest known limitations.
- No prototype or planned capability may be represented as shipped.

## Canonical 12-project roadmap

The umbrella README and `project.json` define the following technical release sequence:

| Release | Project | Intended purpose | Snapshot status |
|---:|---|---|---|
| 01 | CLAUS-0 | Local-first persistent intelligence, provenance, retrieval, review | Released v0.1.1; verified build/CI |
| 02 | OPEN-SWARM | Peer-to-peer node coordination and operator-controlled execution | Released v0.1.0; CI passing; early foundation, not production-scale swarm |
| 03 | MODEL-LAB | Local model research, training experiments, reproducible evaluation | Released v0.2.0; CI and release workflow passing |
| 04 | ADVERSARY-ATLAS | Roadmap says security-tool/framework registry with capabilities, license, risk, provenance, defensive-use metadata | In progress; current implementation is an IOC/evidence registry; scope alignment required |
| 05 | OPEN-SECURITY-LAB | Isolated authorized AI red-team and defensive evaluation harnesses | Planned |
| 06 | OPEN-OSINT | Public-source discovery and verifiable research workflows | Planned |
| 07 | AGENT-VAULT | Portable agent skills and reusable workflows | Planned |
| 08 | REPRODUCE | Independent reproduction tooling | Planned |
| 09 | LOCAL-FIRST | Local inference and developer infrastructure | Planned |
| 10 | SWARM-TRUST | Node identity, permissions, trust and safety boundaries | Planned |
| 11 | OPEN-BENCH | Public benchmarks and transparent evaluations | Planned |
| 12 | PEPECLAUS-CORE | Shared standards and interoperability | Planned |

The umbrella repository itself is the public front door, not one of the 12 technical release numbers. Counting the umbrella repository plus the first four technical projects yields five repositories, but only four technical roadmap releases.

## Repository evidence snapshot

### Umbrella: Pepe-Claus

- URL: https://github.com/PepeClaus69/Pepe-Claus
- Default branch: `main`
- Latest observed commit prefix: `f81b1f41d1` — "Add holiday release program and CLAUS-0 acceptance criteria".
- Recent historical documentation-quality workflow runs included failures (run IDs `51296355902`, `51295805508`); an earlier run `51295121231` passed. The inspected failure was caused by a stale identity-safeguard grep (`Canonical identity rule`) in the workflow.
- The current default-branch tree inspected during this audit did not contain `.github/workflows/docs.yml`; therefore those failures belong to an older workflow revision and there is no current docs workflow to rerun. A maintained documentation CI workflow remains a follow-up item if desired.
- No GitHub Releases were present in the checked release list.

### Release 01: CLAUS-0

- URL: https://github.com/PepeClaus69/CLAUS-0
- Latest observed commit prefix: `2468e3b3ec`.
- GitHub Releases API confirms **v0.1.1** published 2026-12-23 with wheel and source distribution; v0.1.0 also exists.
- Recent tests workflow runs completed successfully, including run `51418348879` on the latest observed commit.
- Corrected during this audit: README now states v0.1.1 is published and links directly to its release assets.
- README documents Python 3.10–3.13 on Ubuntu and Python 3.12 on Windows; macOS is not in the stated verification matrix.

### Release 02: OPEN-SWARM

- URL: https://github.com/PepeClaus69/Open-Swarm-By-PepeClaus
- Latest observed commit prefix: `be0e15b3d9`.
- GitHub Releases API confirms **v0.1.0** published 2026-12-24 with wheel and source distribution.
- Latest observed CI run `51509521759` completed successfully.
- README documents Python 3.10–3.13 on Ubuntu and includes signed peer federation, worker leases, durable callback outbox, Docker/Compose, and integration tests.
- Important limits are explicitly documented: no autonomous multi-hop routing, consensus, exactly-once execution, worker cryptographic identity, key rotation/revocation, or independent security audit.
- Corrected during this audit: README now identifies v0.1.0 as the published initial release.

### Release 03: MODEL-LAB

- URL: https://github.com/PepeClaus69/MODEL-LAB
- Latest observed commit prefix: `ada5dd256e`.
- GitHub Releases API confirms **v0.2.0** published 2026-12-24 with wheel and source distribution.
- Latest observed CI run `51525160704` and release workflow run `51525160800` completed successfully.
- README documents local classical text-classification baselines and a small trainable neural classifier, reproducible experiment suites, tuning, artifacts, and local inference.
- Explicitly not a transformer, foundation model, GPU trainer, general chat assistant, or state-of-the-art performance claim.

### Release 04: ADVERSARY-ATLAS

- URL: https://github.com/PepeClaus69/ADVERSARY-ATLAS
- Latest observed documentation commit: `9b42966389d0` — Linux support added to README.
- Latest CI run `51635958574` completed successfully on that commit; previous matrix run `51628124969` also passed.
- CI uses `ubuntu-latest` with Python 3.10, 3.11, and 3.12; lint and pytest pass.
- Current files include a Python package, CLI, indicator normalization, evidence/indicator models, JSONL store, completeness scoring, tests, CI, architecture/security docs, and MIT license.
- No GitHub Release was present in the checked release list.
- **Scope mismatch:** roadmap purpose is a security-tool/framework registry; current code is an IOC registry for IPs, domains, URLs, SHA-256 hashes, and emails with evidence records. Do not mark release-ready until the project owner approves a scope alignment or the planned registry functionality is implemented.
- No live threat feed, network scanner, attribution engine, malware verdict, or automated response is shipped.

## Discrepancies found during continuity audit

1. **OPEN-SWARM historical memory conflict:** prior conversation summaries contain contradictory claims about an empty repository versus a working MVP. Current GitHub evidence resolves the present state: non-empty repository, v0.1.0 release, and successful CI. Historical claims should not be repeated as current facts.
2. **CLAUS-0 stale release status:** README says publication is pending, but GitHub Releases API shows v0.1.1 published with assets.
3. **OPEN-SWARM stale release status:** README says first-release candidate, but GitHub Releases API shows v0.1.0 published with assets.
4. **ADVERSARY-ATLAS scope drift:** current IOC/evidence implementation differs from umbrella roadmap's security-tool/framework registry.
5. **Umbrella CI failure:** recent documentation-quality workflow failures need inspection and a clean rerun.
6. **Numbering/count ambiguity:** umbrella repository is not Release 01; CLAUS-0 is Release 01. Umbrella + four technical repositories equals five repositories total.

## Next actions

1. Decide ADVERSARY-ATLAS scope: extend it into the roadmap's tool/framework registry, or formally revise the umbrella roadmap and machine-readable project metadata to include the IOC/evidence registry.
2. Add a maintained umbrella documentation CI workflow if automated identity/documentation checks are still required.
3. Add a small cross-repository status check or release manifest so release numbers, tags, and project purposes cannot silently drift.
4. Re-run this audit before any public claim that the full ecosystem or any release is production-ready.

## Evidence policy

This file records the evidence observed on the snapshot date, not permanent truth. A later maintainer must check live repository state and update this ledger. When evidence cannot be retrieved, mark the item unknown rather than infer success.
