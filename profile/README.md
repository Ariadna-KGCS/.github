# Ariadna · KGCS

**A deterministic grounding layer that lets AI systems reason about cybersecurity without hallucination.**

KGCS (Knowledge Graph for CyberSecurity) agents answer by following an explicit causal chain through a knowledge graph built from 13 published sources (the ten standards of the chain, plus the KEV, EPSS and ATLAS datasets) — never by guessing.

<p align="left">
  <img src="https://raw.githubusercontent.com/Ariadna-KGCS/.github/main/profile/assets/causal-chain.svg" alt="The KGCS causal chain: CPE → CVE/CVSS → CWE → CAPEC → ATT&amp;CK → {D3FEND, CAR, SHIELD, ENGAGE}. Beside it, unlit: KEV, EPSS and SSVC hang from CVE; ATLAS is a parallel matrix adapted from ATT&amp;CK." width="920"/>
</p>

The name is Ariadne's thread — the guide through the labyrinth. And hidden in plain sight: **AR·IA·DNA** — the DNA of grounded AI reasoning.

## How it works

Every answer is a traversal. A platform (CPE) is linked to its vulnerabilities (CVE, scored with CVSS), each vulnerability to its underlying weakness (CWE), each weakness to the attack patterns that exploit it (CAPEC), each pattern to adversary techniques (ATT&CK), and each technique to defensive countermeasures (D3FEND), analytics (CAR), and deception/engagement playbooks (SHIELD, ENGAGE). No shortcut edges, no merged identifiers, full source provenance.

Beside the chain, never inside it:

- **Decision inputs.** The CISA KEV catalog, FIRST EPSS scores and SSVC decisions hang from each vulnerability, stored as published, with their date and version. KGCS does not compute, combine or reinterpret them.
- **MITRE ATLAS.** A parallel matrix for AI systems, linked to ATT&CK only where ATLAS itself declares the link.

KGCS holds published, reproducible sources only, and changes only with a new build.

## Current release

| Component | Release |
|---|---|
| Standard | [`kgcs-spec` v1.2.1](https://github.com/Ariadna-KGCS/kgcs-spec/releases/tag/v1.2.1) |
| Pipeline | [`kgcs-pipeline` v1.2.1](https://github.com/Ariadna-KGCS/kgcs-pipeline/releases/tag/v1.2.1) |
| Graph | [`dataset-v1.2.1`](https://github.com/Ariadna-KGCS/kgcs-pipeline/releases/tag/dataset-v1.2.1): Neo4j dump of the build of 2026-11-27, with 7,203,640 nodes and 43,400,274 relationships (433,070 CVE records) |
| Evidence | [The run directory of that build](https://github.com/Ariadna-KGCS/kgcs-pipeline/tree/main/docs/fresh-load/runs/2026-11-27-kgcs-2026-11-27): counts, validations, a sample of individual records and what was not verified. 34 of 35 post-load checks pass; the one that fails is documented there. |

## Repositories

| Repo | What it is |
|---|---|
| [kgcs-spec](https://github.com/Ariadna-KGCS/kgcs-spec) | **The KGCS standard** — OWL ontology, SHACL shapes, mappings and machine-readable contracts. Everything else pins a released version of this repo. |
| [kgcs-pipeline](https://github.com/Ariadna-KGCS/kgcs-pipeline) | **ETL pipeline** — downloads the 13 sources (NIST NVD, MITRE, CISA KEV, FIRST EPSS), builds the Neo4j graph in causal-chain order and validates it. Each published graph dump is a release of this repo. |
| [kgcs-server](https://github.com/Ariadna-KGCS/kgcs-server) | **Grounded query layer** — schema-driven Systems/Offensive/Defensive agents, orchestrator, and an MCP path so any MCP-capable AI assistant (e.g. Claude) can query the graph directly. See `docs/mcp/install-guide.md`. Pinned to `kgcs-spec` 1.0.0 today. |
| [kgcs-explorer](https://github.com/Ariadna-KGCS/kgcs-explorer) | **Interactive graph explorer** — schema browser, entity search, causal-chain traversal and rankings over a loaded KGCS graph. |

## Getting started

The fastest path: restore a ready-made KGCS graph and query it from your own Claude
Desktop app — no pipeline run, ~10-15 minutes, most of it a download. The quickstart restores
the v1.0.0 graph (`dataset-v1.0.0`), the version `kgcs-server` is pinned to.

**→ [5-minute quickstart](https://github.com/Ariadna-KGCS/kgcs-server/blob/main/docs/mcp/quickstart.md)** ([versió en català](https://github.com/Ariadna-KGCS/kgcs-server/blob/main/docs/mcp/quickstart.ca.md))

Once connected, two tutorials show what a grounded traversal looks like end to end: a [SOC investigation](https://github.com/Ariadna-KGCS/kgcs-server/blob/main/docs/mcp/soc-investigation-tutorial.md) (four independent workflows an analyst runs during a shift) and a full [incident lifecycle](https://github.com/Ariadna-KGCS/kgcs-server/blob/main/docs/mcp/incident-lifecycle-tutorial.md) walkthrough (CVE-2021-44228 / Log4Shell, through every NIST SP 800-61 phase).

Need the full reference instead — every option, every failure mode? See `kgcs-server`'s [install guide](https://github.com/Ariadna-KGCS/kgcs-server/blob/main/docs/mcp/install-guide.md).

The newest graph, with the decision inputs and ATLAS, is [`dataset-v1.2.1`](https://github.com/Ariadna-KGCS/kgcs-pipeline/releases/tag/dataset-v1.2.1). Its release notes carry the restore steps and the checksum. It needs Neo4j Enterprise Edition (block store format) and its restore was tested on Neo4j 2026.09.0.

### Building the graph from source

Prefer to build the graph yourself instead of loading a published dump:

```bash
git clone https://github.com/Ariadna-KGCS/kgcs-pipeline.git
cd kgcs-pipeline && pip install -r requirements.txt
python scripts/sync_spec.py                 # materialize the pinned kgcs-spec release
python scripts/download.py --standard all   # download the 13 sources (several GB)
cp .env.example .env                        # set the Neo4j connection
python scripts/run_all_etl.py               # constraints, nodes, relationships
```

It needs Python 3.11+ and a running Neo4j instance. The last full build ran on Neo4j 2026.09.0 and its load took 72 minutes on a workstation. The procedure, with the checks to run before and after loading, is in [`docs/fresh-load.md`](https://github.com/Ariadna-KGCS/kgcs-pipeline/blob/main/docs/fresh-load.md).

## Research

Every KGCS release is frozen and reproducible. v1.0 stays as published; the decision inputs (KEV, EPSS, SSVC) and the ATLAS module arrived as versioned successors (`kgcs-spec` v1.2.0 and v1.2.1), and future versions will land the same way. Each design decision is recorded as an ADR in [`kgcs-spec/docs/adr`](https://github.com/Ariadna-KGCS/kgcs-spec/tree/main/docs/adr).

Under study: how an organisation's own data can reference KGCS without ever being written into it (ADR-0005, proposed), and detection-layer sources (Sigma, OCSF). A companion paper on grounded (neurosymbolic) AI reasoning over the graph is in preparation.

## License

Code and specification: Apache 2.0.

The data is not ours. CPE, CVE, CVSS, CWE, CAPEC, ATT&CK, D3FEND, CAR, SHIELD, ENGAGE, ATLAS, KEV, EPSS and SSVC remain the property of their respective owners (NIST, MITRE, CISA, FIRST and the CVE Program), each under its own terms; KGCS models their semantics and preserves source-specific provenance. Sources, terms and licence texts are in [`DATASET-NOTICE.md`](https://github.com/Ariadna-KGCS/kgcs-pipeline/blob/main/DATASET-NOTICE.md), and they travel with every graph dump.
