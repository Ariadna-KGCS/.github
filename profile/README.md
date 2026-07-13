# Ariadna · KGCS

**A deterministic grounding layer that lets AI systems reason about cybersecurity without hallucination.**

KGCS (Knowledge Graph for CyberSecurity) agents answer by following an explicit causal chain through a knowledge graph built from ten authoritative sources — never by guessing.

<p align="center">
  <img src="https://raw.githubusercontent.com/Ariadna-KGCS/.github/main/profile/assets/causal-chain.svg" alt="The KGCS causal chain: CPE → CVE/CVSS → CWE → CAPEC → ATT&amp;CK → {D3FEND, CAR, SHIELD, ENGAGE}" width="920"/>
</p>

The name is Ariadne's thread — the guide through the labyrinth. And hidden in plain sight: **AR·IA·DNA** — the DNA of grounded AI reasoning.

## How it works

Every answer is a traversal. A platform (CPE) is linked to its vulnerabilities (CVE, scored with CVSS), each vulnerability to its underlying weakness (CWE), each weakness to the attack patterns that exploit it (CAPEC), each pattern to adversary techniques (ATT&CK), and each technique to defensive countermeasures (D3FEND), analytics (CAR), and deception/engagement playbooks (SHIELD, ENGAGE). No shortcut edges, no merged identifiers, full source provenance.

## Repositories

| Repo | What it is |
|---|---|
| [kgcs-spec](https://github.com/Ariadna-KGCS/kgcs-spec) | **The KGCS standard** — OWL ontology, SHACL shapes, mappings and machine-readable contracts. Everything else pins a released version of this repo. |
| [kgcs-pipeline](https://github.com/Ariadna-KGCS/kgcs-pipeline) | **ETL pipeline** — downloads the NVD/MITRE sources and builds the Neo4j graph in causal-chain order. Start here to deploy KGCS locally. |

More components (query server with schema-driven agents, infrastructure, graph explorer) are being prepared for release.

## Research

KGCS v1.0 is a frozen, reproducible baseline — and the subject of ongoing research. Work in progress explores the next version of the spec: extending the causal chain with prioritization and exploitation-evidence signals (KEV, EPSS, SSVC), richer vulnerability semantics (CVE 5.x, VEX) and detection-layer standards (OCSF, Sigma), while deprecating sources that are no longer maintained upstream. Future spec versions will land here as versioned successors — the v1.0 artifacts stay frozen. A companion paper on grounded (neurosymbolic) AI reasoning over the graph is in preparation; a preprint will be linked here when available.

## Getting started

```bash
git clone https://github.com/Ariadna-KGCS/kgcs-pipeline.git
cd kgcs-pipeline && pip install -r requirements.txt
python sync_spec.py && python download.py --standard all
python run_all_etl.py    # requires a running Neo4j 5.x
```

## License

Apache 2.0. CPE, CVE, CVSS, CWE, CAPEC, ATT&CK, D3FEND, CAR, SHIELD and ENGAGE remain the property of their respective owners (NIST, MITRE); KGCS models their semantics and preserves source-specific provenance.
