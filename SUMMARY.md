# Translation Jobs Report — PROD Author

*5 day(s): 2026-11-28, 2026-11-29, 2026-12-01, 2026-12-02, 2026-12-03*

[**View full dashboard →**](https://adeporra.github.io/rm-translation-reports/)

## Summary

| Metric | Value |
|--------|-------|
| **Total Jobs** | 461 |
| **Approved** | 455 |
| **Errors** | 0 |
| **Stuck** | 3 |
| **Unknown** | 3 |
| **Retried & Recovered** | 7 |
| **Avg Duration** | 12.7s |
| **Min / Max** | 1.7s / 3m 7.3s |
| **API Requests** | 2,602 |
| **Total Tokens** | 6,283,412 |
| **Prompt / Completion** | 4,849,112 / 1,434,300 |

## Per-day breakdown

| Date | Jobs | Approved | Errors | Stuck | Unknown | Retried | Total Tokens |
|------|------|---------|--------|-------|--------|---------|-------------|
| 2026-11-28 | 54 | 54 | 0 | 0 | 0 | 0 | 916,338 |
| 2026-11-29 | 30 | 30 | 0 | 0 | 0 | 0 | 413,052 |
| 2026-12-01 | 237 | 232 | 0 | 3 | 2 | 7 | 2,949,029 |
| 2026-12-02 | 123 | 122 | 0 | 0 | 1 | 0 | 1,848,753 |
| 2026-12-03 | 17 | 17 | 0 | 0 | 0 | 0 | 156,240 |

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
| ReplicationSquadListener | 903,202 |
| ReplicationNewsAssemblyListener | 392,944 |
| Language copy not found | 132,473 |
| TranslateHrefAttributes | 27,365 |
| Error executing workflow | 24,966 |
| ResourceUtils commit | 24,120 |
| LockUtil contention | 9,388 |
| ThumbnailServlet | 590 |
| TicketAssemblyTranslationServiceImpl | 418 |
| TranslationCleanupJobConsumer | 290 |

*Generated 2026-12-04 14:22*
