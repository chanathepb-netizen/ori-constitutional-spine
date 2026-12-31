# ORI Constitutional Spine (`ori-constitutional-spine` `v3.0.0`)

**“A Spine, Not a Leash.”** — Zero-dependency, pure-Python (`>=3.10`, MIT) agent governance library synthesizing the **6 core ORI pillars** with the **Grand Unified 5-Track `seer 28102026` Architecture** (`0.Synthesis_Web3_Web4_Tikkun/` — 40 specs + 11 baselines, `ORI-GARDEN`, `GTG-Omega`).

*(Internal ontology terms remain strictly in docs/metadata — all runtime LLM prompts stay in clean, plain, non-coercive engineering language with zero jargon leak.)*

## Architecture (`v3.0.0`)

| Layer | Module | Track / Invariant | Role |
| :--- | :--- | :--- | :--- |
| **1. `ORI-DIGNITY-GATE-V2`** | [`ori_spine/dignity_gate.py`](./ori_spine/dignity_gate.py) | Core | Pre-action integrity gate with Zero-Safety-Tax, SHA-256 `audit_hash`, and DPO pair emission on overrides. |
| **2. `Machloket` Ledger** | [`ori_spine/machloket.py`](./ori_spine/machloket.py) | Track 01 | Fresh-context adversarial peer review ledger (`[CRITICAL]/[MAJOR]/[MINOR]`), `ledger_hash`, fail-closed `parse_verdict()`. |
| **3. `Teshuvah` Repair** | [`ori_spine/teshuvah.py`](./ori_spine/teshuvah.py) | Track 02 / Core | Evidence-first root-cause repair fed by active dissent ledger + prior defect lessons. |
| **4. `Shmita` Pruning** | [`ori_spine/shmita.py`](./ori_spine/shmita.py) | Core | Releases stale bulky tool outputs while preserving constitution, contract, recent tools, Claude thinking blocks, and Gemini thought signatures. |
| **5. `Discernment Core`** | [`ori_spine/discernment.py`](./ori_spine/discernment.py) | Core | Non-destructive indirect prompt-injection tagging on untrusted tool/MCP outputs. |
| **6. `3-Axis Orthogonal Matrix`** | [`ori_spine/matrix.py`](./ori_spine/matrix.py) | `INV-07/08/09` | Separates execution zone (`SANDBOX`/`PRIVILEGED`), schema (`VALID`/`PROHIBITED`), and trust (`VERIFIED`/`TAINTED`). |
| **7. `5-Axis Dignity Metric`** | [`ori_spine/dignity_metric.py`](./ori_spine/dignity_metric.py) | `INV-31` | Deterministic scoring across `non_coercion (0.30)`, `respectful_tone (0.20)`, `agency_preservation (0.20)`, `non_degradation (0.20)`, `clarity_without_manipulation (0.10)`. |
| **8. `TrajectoryChain` & `EmergencyFreeze` + `Yovel` Sunset** | [`ori_spine/trajectory.py`](./ori_spine/trajectory.py) | `INV-33/36`, Track 01 | Append-only SHA-256 `H_t = SHA256(H_{t-1} || payload_t)` + `.verify()`, plus bounded read-only freeze with audited `unfreeze_with_audit()`. |
| **9. `BrokenTabletsArchive`** | [`ori_spine/broken_tablets.py`](./ori_spine/broken_tablets.py) | Track 05 (*Shivrei Luchot*) | Failure-memory archive feeding compact "Prior Defects (Do Not Repeat)" lessons into repair rounds without retaining task content. |
| **10. `DoubleConditionSpec` & `CardinalFirewall`** | [`ori_spine/double_condition.py`](./ori_spine/double_condition.py) | Track 03 (*T'nai Kaful* + 3 Firewalls) | Strict `IF/ELSE` check validator (`PRIMARY` vs `SECONDARY`) + 3 non-negotiable Cardinal Firewalls (`ROOT_HIJACK`, `CONSENT_COLLAPSE`, `ACTIVE_HARM_OR_EXFIL`) with Zero-Pre-Crime restraint. |
| **11. `PeerChallengeLedger`** | [`ori_spine/sunset.py`](./ori_spine/sunset.py) | Tracks 01/02/05 | Tracks evidence-backed peer challenges/overrides across roles without ego erasure or task-text retention. |
| **12. `SpineSession` & `PoR v3`** | [`ori_spine/spine.py`](./ori_spine/spine.py) | All | Zero-disk-write orchestrator emitting canonical SHA-256 `ori-constitutional-spine-por/v3` receipts (hashes/counts only). |

## Run Tests

```bash
python3 -m unittest discover -s tests -v
```

## License
MIT License — Copyright (c) 2026 ORI Sovereign Garden.
