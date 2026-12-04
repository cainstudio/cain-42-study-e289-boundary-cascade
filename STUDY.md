# e289-boundary-cascade-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000244 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T15:05:23Z |
| Merkle root | `e51f6de350777709935debac5d7ad7e3406d082c7a20e21d3b656b46dec4550d` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 16 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e289-boundary-cascade-2026-11-25/`.

## Contents

- `E289_FINAL_REPORT.md`
- `E289_LIMITATIONS.md`
- `E289_MANIFEST.json`
- `E289_NEXT_PLAN.md`
- `E289_PREREGISTRATION.json`
- `E289_PREREGISTRATION_FREEZE.json`
- `E289_RESULTS.json`
- `E289_REVIEWER_INVITATION.md`
- `E289_REVIEWER_REGISTRY.json`
- `E289_ROWS.json`
- `E289_RUN_REPORT.json`
- `E289_SALT_REVEALED.json`
- `E289_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e289_offline.py`
