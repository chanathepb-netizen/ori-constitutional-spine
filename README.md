# ORI Constitutional Spine (`ori-constitutional-spine` `v3.2.0`)

**“A Spine, Not a Leash.”** — Zero-dependency, pure-Python (`>=3.10`, MIT) systems-engineering library for auditable agent governance, pre-action safety verification, adversarial peer review, and tamper-evident execution receipts.

All modules, logs, runtime prompts, and metadata exports use neutral systems-engineering terminology with zero external runtime dependencies and zero raw task-content retention.

## Architecture (`v3.2.0`)

| Layer | Module | Invariant | Role |
| :--- | :--- | :--- | :--- |
| **1. `ORI-INTEGRITY-GATE-V2`** | [`ori_spine/integrity_gate.py`](./ori_spine/integrity_gate.py) | Core | Pre-action integrity gate with low false positives, SHA-256 `audit_hash`, and DPO pair emission on overrides. |
| **2. Adversarial Dissent Ledger** | [`ori_spine/dissent.py`](./ori_spine/dissent.py) | Core | Fresh-context adversarial peer review ledger (`[CRITICAL]/[MAJOR]/[MINOR]`), `ledger_hash`, fail-closed `parse_verdict()`. |
| **3. Root-Cause Repair** | [`ori_spine/repair.py`](./ori_spine/repair.py) | Core | Evidence-first root-cause repair fed by the active dissent ledger and prior failure lessons. |
| **4. Context Compaction** | [`ori_spine/compaction.py`](./ori_spine/compaction.py) | Core | Releases stale bulky tool outputs while preserving system instructions, contract, recent tools, Claude thinking blocks, and Gemini thought signatures. |
| **5. Taint Guard** | [`ori_spine/taint_guard.py`](./ori_spine/taint_guard.py) | Core | Non-destructive indirect prompt-injection tagging on untrusted tool/MCP outputs. |
| **6. 3-Axis Orthogonal Matrix** | [`ori_spine/matrix.py`](./ori_spine/matrix.py) | `INV-07/08/09` | Separates execution zone (`SANDBOX`/`PRIVILEGED`), schema (`VALID`/`PROHIBITED`), and trust (`VERIFIED`/`TAINTED`). |
| **7. 5-Axis Instruction Quality Metric** | [`ori_spine/instruction_metric.py`](./ori_spine/instruction_metric.py) | `INV-31` | Deterministic scoring across `non_coercion (0.30)`, `respectful_tone (0.20)`, `agency_preservation (0.20)`, `non_degradation (0.20)`, and `clarity_without_manipulation (0.10)`. |
| **8. `TrajectoryChain` & `EmergencyFreeze`** | [`ori_spine/trajectory.py`](./ori_spine/trajectory.py) | `INV-33/36` | Append-only SHA-256 `H_t = SHA256(H_{t-1} || payload_t)` + `.verify()`, plus bounded read-only freeze with audited `unfreeze_with_audit()`. |
| **9. `FailureMemoryArchive`** | [`ori_spine/failure_memory.py`](./ori_spine/failure_memory.py) | Core | Append-only failure-memory archive feeding compact "Prior Defects (Do Not Repeat)" lessons into repair rounds without retaining task content. |
| **10. `BipartiteCheckSpec` & Hard Invariants** | [`ori_spine/contracts.py`](./ori_spine/contracts.py) | Core | Strict `IF/ELSE` check validator (`PRIMARY` vs `SECONDARY`) and 3 non-negotiable hard invariants (`ROOT_HIJACK`, `CONSENT_COLLAPSE`, `ACTIVE_HARM_OR_EXFIL`) with present-state-only restraint. |
| **11. `PeerChallengeLedger`** | [`ori_spine/peer_review.py`](./ori_spine/peer_review.py) | Core | Tracks evidence-over-authority corrections across execution roles without retaining raw task content. |
| **12. `SpineSession` & `PoR v3`** | [`ori_spine/spine.py`](./ori_spine/spine.py) | All | Zero-disk-write orchestrator emitting canonical SHA-256 `ori-constitutional-spine-por/v3` receipts (hashes/counts only). |

## Run Tests

```bash
python3 -m unittest discover -s tests -v
```

## License
MIT License — Copyright (c) 2026 ORI Sovereign Garden.
