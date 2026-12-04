# e470-gma-assurance-certificate-2026-11-29

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One certificate for twelve sealed records.

| | |
|---|---|
| OMEGA seal | OMEGA-000000822 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T21:18:56Z |
| Merkle root | `ebfd72a062fbc27de4e5f82a7a02fd2e73c4ee52fc1dde38b70e9a812aa29e53` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 16 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e470-gma-assurance-certificate-2026-11-29/`.

## Contents

- `GMA_CERTIFICATE.json`
- `GMA_LIMITATIONS.md`
- `GMA_MANIFEST.json`
- `GMA_OMEGA_SEAL.json`
- `GMA_PUBKEY.pem`
- `GMA_PUBLIC_SUMMARY.md`
- `GMA_README.md`
- `GMA_SCOPE.json`
- `GMA_SEAL_SNAPSHOT.json`
- `GMA_SIGNED_BODY.json`
- `GMA_TAMPER_RESULTS.json`
- `GMA_VERIFICATION_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_gma_offline.py`
