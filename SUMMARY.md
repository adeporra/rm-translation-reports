# Translation Jobs Report — PROD Author

*6 day(s): 2026-11-28, 2026-11-29, 2026-12-01, 2026-12-02, 2026-12-03, 2026-12-04*

[**View full dashboard →**](https://adeporra.github.io/rm-translation-reports/)

## Summary

| Metric | Value |
|--------|-------|
| **Total Jobs** | 496 |
| **Approved** | 490 |
| **Errors** | 0 |
| **Stuck** | 3 |
| **Unknown** | 3 |
| **Retried & Recovered** | 7 |
| **Avg Duration** | 12.1s |
| **Min / Max** | 1.7s / 3m 7.3s |
| **API Requests** | 2,778 |
| **Total Tokens** | 6,585,861 |
| **Prompt / Completion** | 5,117,433 / 1,468,428 |

## Per-day breakdown

| Date | Jobs | Approved | Errors | Stuck | Unknown | Retried | Total Tokens |
|------|------|---------|--------|-------|--------|---------|-------------|
| 2026-11-28 | 54 | 54 | 0 | 0 | 0 | 0 | 916,338 |
| 2026-11-29 | 30 | 30 | 0 | 0 | 0 | 0 | 413,052 |
| 2026-12-01 | 237 | 232 | 0 | 3 | 2 | 7 | 2,949,029 |
| 2026-12-02 | 123 | 122 | 0 | 0 | 1 | 0 | 1,848,753 |
| 2026-12-03 | 17 | 17 | 0 | 0 | 0 | 0 | 156,240 |
| 2026-12-04 | 35 | 35 | 0 | 0 | 0 | 0 | 302,449 |

## Retry detection

| Date | # | Job ID | Project | Language | Detail | Status |
|------|---|--------|---------|----------|--------|--------|
| 2026-12-01 | 25 | `translationjob1984` | Alejandro Ai Translation Project | EN-US | API call failed (api_payload_dump) → retried → APPROVED | APPROVED |
| 2026-12-01 | 32 | `translationjob1911` | Gonzalo Ai Translation Project | EN-US | API call failed (api_payload_dump) → retried → APPROVED | APPROVED |
| 2026-12-01 | 37 | `translationjob1914` | Gonzalo Ai Translation Project | JA-JP | API call failed (api_payload_dump) → retried → APPROVED | APPROVED |
| 2026-12-01 | 56 | `translationjob1917` | Gonzalo Ai Translation Project | EN-US | API call failed (api_payload_dump) → retried → APPROVED | APPROVED |
| 2026-12-01 | 59 | `translationjob1988` | Alejandro Ai Translation Project | EN-US | API call failed (api_payload_dump) | IN_PROGRESS |
| 2026-12-01 | 61 | `translationjob1989` | Alejandro Ai Translation Project | EN-US | API call failed (api_payload_dump) | IN_PROGRESS |
| 2026-12-01 | 62 | `translationjob2321` | Maria Ai Translation Project | EN-US | API call failed (api_payload_dump) → retried → APPROVED | APPROVED |

## Top error categories

| Category | Total |
|----------|-------|
| ReplicationSquadListener | 1,067,216 |
| ReplicationNewsAssemblyListener | 523,994 |
| Language copy not found | 149,780 |
| TranslateHrefAttributes | 29,966 |
| ResourceUtils commit | 25,984 |
| Error executing workflow | 25,912 |
| LockUtil contention | 10,555 |
| ThumbnailServlet | 710 |
| TicketAssemblyTranslationServiceImpl | 482 |
| TranslationCleanupJobConsumer | 416 |

*Generated 2026-12-05 15:15*
