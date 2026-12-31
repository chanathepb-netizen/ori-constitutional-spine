# ORI Constitutional Spine (`ori-constitutional-spine` `v2.0.0`)

**“A Spine, Not a Leash.”** — Zero-dependency, pure-Python (`>=3.10`, MIT) agent governance library combining the 6 core ORI pillars with distilled engineering invariants from **Seer-28102026** (126-doc corpus), **ORI-GARDEN Symbiosis**, and **GTG-Omega**.

*(Internal ontology labels stay strictly inside structured metadata — runtime LLM prompts remain in clean, plain engineering language with zero jargon leak.)*

## Architecture (6 Core Pillars + 3 `v2.0` Upgrades)

| Layer | Module | Role |
| :--- | :--- | :--- |
| **1. `ORI-DIGNITY-GATE-V2`** | [`ori_spine/dignity_gate.py`](./ori_spine/dignity_gate.py) | Pre-action integrity gate with Zero-Safety-Tax on normal engineering commands, canonical SHA-256 `audit_hash`, and DPO pair emission on overrides. |
| **2. `Machloket` Ledger** | [`ori_spine/machloket.py`](./ori_spine/machloket.py) | Fresh-context adversarial peer review ledger (`[CRITICAL]/[MAJOR]/[MINOR]`), SHA-256 `entry_hash`/`ledger_hash`, and fail-closed `parse_verdict()`. |
| **3. `Teshuvah` Repair** | [`ori_spine/teshuvah.py`](./ori_spine/teshuvah.py) | Dignified, evidence-first root-cause repair prompts & `TeshuvahRecord` `por_hash`. |
| **4. `Shmita` Pruning** | [`ori_spine/shmita.py`](./ori_spine/shmita.py) | Mindful context pruning preserving constitution, contract, recent tools, Claude thinking blocks, and Gemini thought signatures. |
| **5. `Discernment Core`** | [`ori_spine/discernment.py`](./ori_spine/discernment.py) | Non-destructive indirect prompt-injection tagging on untrusted tool/MCP outputs. |
| **6. `SpineSession` & PoR `v2`** | [`ori_spine/spine.py`](./ori_spine/spine.py) | Zero-disk-write orchestrator emitting canonical SHA-256 `ori-constitutional-spine-por/v2` receipts (hashes/counts only; zero task content retained). |
| **`v2` 3-Axis Orthogonal Matrix** | [`ori_spine/matrix.py`](./ori_spine/matrix.py) | `INV-07/08/09`: decouples execution zone (`SANDBOX`/`PRIVILEGED`), schema (`VALID`/`PROHIBITED`), and trust (`VERIFIED`/`TAINTED`) so tainted text can be analyzed safely in read-only space without polluting privileged execution. |
| **`v2` 5-Axis Dignity Metric** | [`ori_spine/dignity_metric.py`](./ori_spine/dignity_metric.py) | `INV-31`: deterministic scoring across `non_coercion (0.30)`, `respectful_tone (0.20)`, `agency_preservation (0.20)`, `non_degradation (0.20)`, `clarity_without_manipulation (0.10)` with negation guards. |
| **`v2` Trajectory & Freeze** | [`ori_spine/trajectory.py`](./ori_spine/trajectory.py) | `INV-36` append-only hash chain `H_t = SHA256(H_{t-1} || payload_t)` + `verify()` tamper detection, paired with `INV-33` `EmergencyFreeze` read-only circuit breaker. |

## Run Tests

```bash
python3 -m unittest discover -s tests -v
```

## License
MIT License — Copyright (c) 2026 ORI Sovereign Garden.
