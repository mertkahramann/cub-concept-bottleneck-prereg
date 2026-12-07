# Preregistration hashes: concept bottleneck study on CUB-200-2011

This repository holds cryptographic commitments to frozen analysis states of a concept bottleneck model study on CUB-200-2011, made **before the official test set was opened**. It contains hashes only. The underlying protocol files can be shared with reviewers on request and checked against these hashes.

## Contents
- `records/<date>_<state>.SHA256SUMS`: SHA-256 digests of every frozen file in that state (protocol documents, analysis configs, model selection, and the unified test lock).
- `records/<date>_<state>.SHA256SUMS.ots`: an OpenTimestamps proof for that digest list, anchored in the Bitcoin blockchain.
- `TIMELINE.md`: the sequence of frozen states.

## Verify
```bash
pip install opentimestamps-client
ots verify records/2026-12-07_pretest-freeze.SHA256SUMS.ots
# with the protocol files in the current directory:
sha256sum -c 2026-12-07_pretest-freeze.SHA256SUMS
```
The OpenTimestamps proof shows the digest list existed no later than the attested time, independently of GitHub.
