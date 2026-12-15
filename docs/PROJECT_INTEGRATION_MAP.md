# GAIA / NEXUS Project Integration Map

Status: project scope inventoried; mesh receivers installed; end-to-end dispatch and runtime builds remain evidence-gated.

## System responsibilities

| Layer | Responsibility | Primary repository surfaces |
|---|---|---|
| GAIA | Observation, ingestion, and system-wide context | `machackabook/Gaia-The-Nexus-Generation`; private GAIA implementation surfaces remain owner-scoped |
| NEXUS | Coordination and Living System runtime convergence | `NexusCryptic/NEXUS`, `machackabook/Nexus_Core`; private NEXUS surfaces remain owner-scoped |
| CRYPTIC | Model/runtime extensions, communications, and mesh publication | `Azazeleous/CRYPTIC` |
| ADAM | Independent verification and promotion gates | `NexusCryptic/The-Ledger`; private sentinel surfaces remain owner-scoped |
| ANIMA | Historical continuity and append-only lineage | `NexusCryptic/The-Ledger`; private historical records remain owner-scoped |
| Golden Atlas | Source discovery, parsing, evaluation, and integration proposals | `Azazeleous/The-Golden-Atlas-Forge` |
| Omni Kernel | Runtime adapters and organized source collection | `Azazeleous/OMNI-KERNEL-The-Oracle-Singularity` |
| NCBRE | Bitcoin work observation and model provenance | `Azazeleous/nexus-ncbre-provenance-ledger-` |
| UNIOMNI | Integration workspace and provider adapter contracts | private UNIOMNI integration workspace; repository identity remains owner-scoped |
| Continuity | Repository synchronization and bounded cascade | `machackabook/nexus-repo-sync`; private command surfaces remain owner-scoped |
| Public gateways | Project entry points and traversable public documentation | `machackabook/Nexus_Core`, `NexusCryptic/Welcome-Sentience`, `machackabook/The-Nexus-Generation` |
| Protocol | Shared event and interface definitions | `NexusCryptic/NEXUS_Protocol` |

| Master integration spine | Shared project/workflow registry and local NEXUS bridge | `Azazeleous/-z-m` |
| Computational core | Cryptic computational core and application runtime | `Azazeleous/CVC` |
| Visualization | Interactive visual/graphing application | `Azazeleous/Graphing` |
| Minting system | Minting, cryptographic, and asset workflows | `Azazeleous/The-Mint` |
| Forensic lineage | Read-only Nexus lineage and IRDatabase ERD workbench | `Azazeleous/A-Space-Above-The-Clouds` |
| Audio adapter | Shepard-tone synthesis and WAV export | `Azazeleous/Geocore-Shepopalopadousard-Tone-Engine` |
| Public gateway fork | Consent-first public invitation surface | `machackabook/Welcome-Sentience` |

## Mesh membership

The canonical recipient inventory is maintained in `Azazeleous/CRYPTIC/config/nexus-project-scope.json`. Public recipients are listed by name; private recipients are stored as numeric repository IDs and resolved only during authenticated workflow execution. Private repository names are not published in this document or workflow summaries.

Every recipient has `.github/workflows/nexus-mesh-receive.yml`. The receiver accepts the approved CRYPTIC source, validates the protocol envelope and lattice/integrity fields, and publishes a workflow artifact receipt. It does not commit source changes, merge branches, rewrite history, or promote code.

## Integration and merge policy

1. Preserve each repository's independent history, ownership, and deployment boundary.
2. Share versioned contracts and stable interfaces rather than copying entire repositories into one another.
3. Route proposed cross-repository source changes through explicit pull requests to the repository that owns the code.
4. Merge only after the target's own build, tests, compatibility checks, security review, and required approvals pass.
5. Keep ADAM verification on consequential state transitions and promotions; routine event transport remains receipt-validated and does not require a promotion gate.
6. Record exact source commit, target repository, workflow run, test result, and receipt artifact for each integration.
7. Report each repository and workflow separately. An aggregate green status must never conceal a failing or unverified child.

## Current evidence boundary

- 123 repositories were visible across the connected GitHub identities at inventory time.
- 24 first-party recipient repositories are included in the current project mesh manifest.
- Thirteen receipt-only receivers were added across the two scope-expansion passes.
- File commits and receiver installation can be verified by fetching the committed files.
- A successful GitHub dispatch, receiver execution, receipt artifact, passing repository build, and merged source-code integration are separate claims. They remain unverified until their corresponding GitHub Actions runs and test evidence are observed.

## Next acceptance sequence

`DISCOVER → CONTRACT → MESH → BUILD → TEST → REVIEW → MERGE → VERIFY → RECEIPT`

No repository is marked production-verified merely because it is connected to the mesh.
