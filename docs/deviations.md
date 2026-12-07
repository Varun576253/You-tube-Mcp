# Decisions, justified deviations and unresolved work

See the [testing record](testing.md) for offline verification and the [project status](../PROJECT_STATUS.md) for release acceptance.

| Decision | Rationale / consequence | Status |
|---|---|---|
| Live derived features and all commits hard-gated | Official policy III.E.4.h still restricts derivation. Section III.L allowances require applicable permission, not lab approval. Policy checked 2026-11-09 against page updated 2026-11-06. | External release blocker TBD-04 |
| No isolated live approval deployment claimed | Unrestricted shell/filesystem tools can edit the local ledger. An isolated trusted runtime/OS policy is required outside this workspace. | External security deployment blocker |
| Greedy relevance playlist selection | Hard limits always hold; optional minimum may fail even if another subset exists. No optimal-fill guarantee in SRS. | Implemented; ADR 005 |
| Candidate channel metadata represented by observed upload text | Source channel has metadata plus <=5 uploads; candidates have observed search-video samples, not full channel uploads or popularity. Coverage is explicit. | Bounded design choice; human relevance review pending |
| No persistent historical snapshots | Avoid indefinite API-data retention. Snapshot basis returns insufficient_history; actual playlist-addition and explicit publication periods are supported. | Supported insufficient-data path, not fabricated history |
| No automatic retries | SRS permits safe read retry, but does not require it. Every failure terminates its workflow; users may retry safe reads with new bounded reservations. | Conservative implementation; rate-limit tests |
| Transport cap thirty seconds | SRS describes ten seconds as proposed; actual request timeout uses remaining workflow time capped at thirty seconds. Deadlines remain thirty/sixty seconds. | Documented proposed-baseline deviation, human design review pending |
| Specific duration bins | <300, 300..900, >900 seconds, with a separate unknown bin. The plan's bins were examples. | Exact boundaries tested |
| Generic schema validation errors | Official SDK rejects malformed schema before domain dispatch; its own error format applies there. Domain errors carry the versioned envelope. | Documented API distinction |
| No automatic reconciliation/restart | Ambiguous operations stop and return durable progress; manual YouTube inspection precedes a new proposal. No blind replay/deletion. | Safety requirement preserved |
| OS file security | POSIX permissions set; Windows user-only ACL and vault isolation require operator verification. | Deployment evidence pending |
| Locked dependencies across OS | Exact Windows resolver output plus explicit Linux OS-keyring supplements; SDK Client tested on Windows. Ubuntu/Python 3.12.15 local validation passed; hosted Ubuntu CI passed; conversational host demonstration pending. | NFR-Q03 external validation |
| Ranking relevance | Explainable scores and deterministic tests, no claim of educational quality or human relevance labels. | TBD-06 human evaluation pending |
| Team and reviews | The team roster and commits are recorded. Independent stage review and release acceptance remain open. | Human review pending |

Official references: [developer policies](https://developers.google.com/youtube/terms/developer-policies), [quota calculator](https://developers.google.com/youtube/data/determine_quota_cost). The quota page checked 2026-11-09 lists search as a separate 100-call daily bucket, one unit each, general allocation 10,000/day, and playlist writes 50 units; actual project allocations still need verification. Live get_video is metadata display/excerpt only, not a similarity or analytics exemption claim.
