# Translation Jobs Report — PROD Author

*3 day(s): 2026-11-28, 2026-11-29, 2026-12-01*

[**View full dashboard →**](https://adeporra.github.io/rm-translation-reports/)

## Summary

| Metric | Value |
|--------|-------|
| **Total Jobs** | 322 |
| **Approved** | 316 |
| **Errors** | 0 |
| **Stuck** | 3 |
| **Unknown** | 3 |
| **Retried & Recovered** | 7 |
| **Avg Duration** | 14.4s |
| **Min / Max** | 1.7s / 3m 7.3s |
| **API Requests** | 1,720 |
| **Total Tokens** | 4,325,879 |
| **Prompt / Completion** | 3,296,184 / 1,029,695 |

## Per-day breakdown

| Date | Jobs | Approved | Errors | Stuck | Unknown | Retried | Total Tokens |
|------|------|---------|--------|-------|--------|---------|-------------|
| 2026-11-28 | 54 | 54 | 0 | 0 | 0 | 0 | 916,338 |
| 2026-11-29 | 30 | 30 | 0 | 0 | 0 | 0 | 413,052 |
| 2026-12-01 | 238 | 232 | 0 | 3 | 3 | 7 | 2,996,489 |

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
| ReplicationSquadListener | 501,539 |
| ReplicationNewsAssemblyListener | 134,576 |
| Language copy not found | 58,182 |
| Error executing workflow | 22,831 |
| TranslateHrefAttributes | 14,448 |
| ResourceUtils commit | 8,146 |
| LockUtil contention | 4,532 |
| ThumbnailServlet | 371 |
| TicketAssemblyTranslationServiceImpl | 196 |
| TranslationCleanupJobConsumer | 146 |

*Generated 2026-12-02 01:20*
