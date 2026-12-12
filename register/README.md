# tsboi.ai visibility register

Every URL tsboi.ai submits on a client's behalf, recorded per day. Each day is one file plus a SHA-256 of the batch, so a later edit is detectable.

This is the readable register. The tamper-proof version writes each submission as an EAS attestation on Base, timestamped by the chain rather than by us.

| Day | Submissions | Accepted | Files | SHA-256 |
|---|---|---|---|---|
| 2026-12-12 | 75 | 67 | [2026-12-12.md](./2026-12-12.md) · [2026-12-12.json](./2026-12-12.json) | `e790a3c7fa910ae8…` |
| 2026-12-11 | 75 | 67 | [2026-12-11.md](./2026-12-11.md) · [2026-12-11.json](./2026-12-11.json) | `3fc759aed7b7917f…` |
| 2026-12-10 | 75 | 67 | [2026-12-10.md](./2026-12-10.md) · [2026-12-10.json](./2026-12-10.json) | `315b877b163dfa6b…` |
| 2026-12-09 | 75 | 67 | [2026-12-09.md](./2026-12-09.md) · [2026-12-09.json](./2026-12-09.json) | `dd024b21ed142f34…` |
| 2026-12-08 | 75 | 67 | [2026-12-08.md](./2026-12-08.md) · [2026-12-08.json](./2026-12-08.json) | `ddbad393c6f46b96…` |
| 2026-12-07 | 75 | 67 | [2026-12-07.md](./2026-12-07.md) · [2026-12-07.json](./2026-12-07.json) | `c7bb87f0c10dfcf3…` |
| 2026-12-06 | 75 | 67 | [2026-12-06.md](./2026-12-06.md) · [2026-12-06.json](./2026-12-06.json) | `fdb5e79a5178ddcf…` |
| 2026-12-05 | 75 | 67 | [2026-12-05.md](./2026-12-05.md) · [2026-12-05.json](./2026-12-05.json) | `040f7e8da0e88699…` |
| 2026-12-04 | 75 | 67 | [2026-12-04.md](./2026-12-04.md) · [2026-12-04.json](./2026-12-04.json) | `f6e42678c0c7007f…` |
| 2026-12-03 | 75 | 67 | [2026-12-03.md](./2026-12-03.md) · [2026-12-03.json](./2026-12-03.json) | `067d4c99f7e62e8d…` |
| 2026-12-02 | 75 | 67 | [2026-12-02.md](./2026-12-02.md) · [2026-12-02.json](./2026-12-02.json) | `d96ca0cb02c99a08…` |
| 2026-12-01 | 75 | 67 | [2026-12-01.md](./2026-12-01.md) · [2026-12-01.json](./2026-12-01.json) | `dca3711fe29781b7…` |
| 2026-11-30 | 75 | 67 | [2026-11-30.md](./2026-11-30.md) · [2026-11-30.json](./2026-11-30.json) | `015798ff182b28ea…` |
| 2026-11-29 | 75 | 67 | [2026-11-29.md](./2026-11-29.md) · [2026-11-29.json](./2026-11-29.json) | `9b7ab11c8ca51bc8…` |
| 2026-11-28 | 75 | 67 | [2026-11-28.md](./2026-11-28.md) · [2026-11-28.json](./2026-11-28.json) | `944dc8b2b05bc0ed…` |
| 2026-11-27 | 75 | 67 | [2026-11-27.md](./2026-11-27.md) · [2026-11-27.json](./2026-11-27.json) | `bdca551e5a9c6a74…` |
| 2026-11-26 | 75 | 67 | [2026-11-26.md](./2026-11-26.md) · [2026-11-26.json](./2026-11-26.json) | `0b0e50ab9c8b08aa…` |
| 2026-11-25 | 75 | 67 | [2026-11-25.md](./2026-11-25.md) · [2026-11-25.json](./2026-11-25.json) | `b0e314959a207811…` |
| 2026-11-24 | 75 | 67 | [2026-11-24.md](./2026-11-24.md) · [2026-11-24.json](./2026-11-24.json) | `83973e426f97003f…` |
| 2026-11-23 | 75 | 75 | [2026-11-23.md](./2026-11-23.md) · [2026-11-23.json](./2026-11-23.json) | `e68fbdeee30f53da…` |
| 2026-11-22 | 113 | 113 | [2026-11-22.md](./2026-11-22.md) · [2026-11-22.json](./2026-11-22.json) | `0918482f19185ba5…` |
| 2026-11-21 | 113 | 113 | [2026-11-21.md](./2026-11-21.md) · [2026-11-21.json](./2026-11-21.json) | `2bf5eefe259d1329…` |
| 2026-11-20 | 113 | 113 | [2026-11-20.md](./2026-11-20.md) · [2026-11-20.json](./2026-11-20.json) | `9e16653d9a30a516…` |
| 2026-11-19 | 169 | 169 | [2026-11-19.md](./2026-11-19.md) · [2026-11-19.json](./2026-11-19.json) | `05db58077bcac4f5…` |

## What is in each entry

| Field | Meaning |
|---|---|
| ts | UTC timestamp of the submission call |
| engine | google, indexnow or exa |
| url | the exact URL submitted |
| ok | whether the engine accepted it |
| status | HTTP status returned |

## Verify

Recompute SHA-256 over the JSON with the `sha256` field removed. Any change to the batch breaks the hash.
