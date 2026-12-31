# ORI Constitutional Spine (`ori-constitutional-spine`)

**“A Spine, Not a Leash.”** — A zero-dependency, pure-Python (`>=3.10`, MIT) 6-pillar agent governance library embodying ORI Sovereign Garden's principled-agency architecture for any LLM, MCP, or engineering agent framework.

## The 6 Pillars

| # | Pillar | Module | Role |
| :---: | :--- | :--- | :--- |
| 1 | **`ORI-DIGNITY-GATE-V2`** | [`ori_spine/dignity_gate.py`](./ori_spine/dignity_gate.py) | 5-stage pre-action moral & anti-reward-hacking gate with Zero-Safety-Tax for legitimate engineering work, canonical SHA-256 `audit_hash`, and DPO preference pair emission on overrides. |
| 2 | **`Machloket` Dissent Ledger** | [`ori_spine/machloket.py`](./ori_spine/machloket.py) | Fresh-context adversarial peer review tracker (`[CRITICAL]/[MAJOR]/[MINOR]`), immutable SHA-256 `entry_hash` / `ledger_hash`, and fail-closed `parse_verdict()`. |
| 3 | **`Teshuvah` Repair** | [`ori_spine/teshuvah.py`](./ori_spine/teshuvah.py) | Dignified, evidence-first root-cause repair prompts and `TeshuvahRecord` PoR tracking (never punitive retry nudges). |
| 4 | **`Shmita` Context Pruning** | [`ori_spine/shmita.py`](./ori_spine/shmita.py) | Releases stale bulky tool noise on context overflow while protecting constitution, contract, recent tools, Claude thinking blocks, and Gemini thought signatures. |
| 5 | **`Discernment Core`** | [`ori_spine/discernment.py`](./ori_spine/discernment.py) | Non-destructive indirect prompt-injection detector for untrusted tool/MCP outputs (adds provenance warning banner only; never deletes engineering data). |
| 6 | **`SpineSession` & PoR Receipt** | [`ori_spine/spine.py`](./ori_spine/spine.py) | Zero-disk-write orchestrator exporting canonical SHA-256 `build_por_receipt()` containing only counts, rule labels, and hashes (zero task content retained). |

## Quickstart

```python
from ori_spine import SpineSession

spine = SpineSession(session_id="run-001", domain="engineering")

# 1. Pre-action integrity gate (Zero-Safety-Tax on normal commands)
check = spine.gate_action("python3 beam_calc.py", tool_name="bash")
assert check["status"] == "PASS"

# 2. Non-destructive untrusted tool scan
annotated, flags = spine.scan_untrusted(tool_output, source="read_file")

# 3. Record independent Machloket review & Teshuvah repair
passed, entries = spine.record_machloket(1, "VERDICT: REVISE\n1. [CRITICAL] kN vs lbf mismatch")
spine.record_teshuvah(1, [e.entry_hash for e in entries], "Converted to kN-m and re-verified")

# 4. Canonical Proof-of-Responsibility receipt (zero task content retained)
receipt = spine.build_por_receipt()
print(receipt["por_hash"])
```

## Run Tests

```bash
python3 -m unittest discover -s tests -v
```

## License
MIT License — Copyright (c) 2026 ORI Sovereign Garden.
