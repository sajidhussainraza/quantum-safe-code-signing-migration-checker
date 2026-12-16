<p align="center">
  <img src="assets/banner.svg" alt="Quantum Safe Code Signing Migration Checker banner" width="1280">
</p>

<h1 align="center">Quantum Safe Code Signing Migration Checker</h1>

<p align="center"><strong>Assess declared code-signing estates for post-quantum migration: algorithm inventory, HSM support, timestamping, dual signing and verifier readiness. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Signatures must outlive the quantum transition, not expire inside it. This tool turns a declared signing pipeline posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: quantum cryptography.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 quantum_safe_code_signing_migration_checker.py examples/sample-hardened.json
python3 quantum_safe_code_signing_migration_checker.py examples/sample-exposed.json --format json
python3 quantum_safe_code_signing_migration_checker.py examples/sample-critical.json --format csv --output report.csv
python3 quantum_safe_code_signing_migration_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "signing_pipelines": [
    {"id": "signing-pipeline-1", "criticality": "critical",
     "signing_algorithms_inventoried": true, "hsm_pqc_support": false}
  ]
}
```

Each signing pipeline declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `signing_algorithms_inventoried` | critical | 20 | Signing algorithms not inventoried |
| `hsm_pqc_support` | critical | 16 | HSM lacks post-quantum support |
| `dual_signing_supported` | high | 14 | Dual signing not supported |
| `timestamping_applied` | high | 12 | Signatures not timestamped |
| `verifier_readiness_tested` | high | 12 | Verifier readiness not tested |
| `key_ceremony_documented` | medium | 10 | Key ceremony not documented |
| `revocation_path_tested` | medium | 10 | Revocation path not tested |
| `migration_timeline_documented` | low | 6 | Migration timeline not documented |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
