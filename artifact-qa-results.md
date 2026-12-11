# Independent artifact QA

On December 11, 2026, independent QA tested the merge base and PR head with identical synthetic fixtures. Each run used a fresh PostgreSQL database and Redis instance, MCP, the artifact HTTP API, and Chrome. The command lines are relative to the QA workspace.

## Before

```text
+zsh:1> work/qa-independent-before/.venv/bin/python work/qa_last_flow.py before
preparing empty database
before verified frozen pin e3d23d8baefe87adfa165742812fe21aacde1ba9 ready with two worker start records
before unassigned name on owner draft: matches nobody guidance
before MCP publish, directory-granted suggestion, exact invitation by email and user ID, invited recipient open/shared list, owner mine passed
before owner credential lifecycle: open 200, delete 200 with matching alias, replacement opens same draft 200
before owner Explore first and next page [10, 4] controls [(true,12),(false,null)], same fourteen rows in descending order
before MCP find returned 18 matching owned titles, List Mine retained all 19 owned documents
before five acknowledged sharing limit updates: 20/20 owner Explore reads matched policy and 20/20 owner opens returned 200
before Chrome Explore first screen 10 cards, Load more reached 14 and disappeared
before owner GET /artifact/list during admin PUT sharing limit | total 13 offset 0 narrowed row indexes (0,) | first count 11 has_more True next_offset 12 tail count 1 | complete ordered page and correct controls False
before owner GET /artifact/list during admin PUT sharing limit | total 13 offset 0 narrowed row indexes (12,) | first count 12 has_more True next_offset 12 tail count 0 | complete ordered page and correct controls False
before owner GET /artifact/list during admin PUT sharing limit | total 14 offset 0 narrowed row indexes (0,) | first count 11 has_more True next_offset 12 tail count 2 | complete ordered page and correct controls False
before owner GET /artifact/list during admin PUT sharing limit | total 26 offset 12 narrowed row indexes (14, 24) | first count 11 has_more True next_offset 24 tail count 1 | complete ordered page and correct controls False
before steady 2 requests/s for 120s success 240/240 latency ms p50 25.1 p99 70.9
before idle to 12-concurrent spike success 48/48 latency ms p50 142.7 p99 411.5
before verified frozen pin e3d23d8baefe87adfa165742812fe21aacde1ba9 ready with two worker start records
before scale 2 instances x 2 workers alternating endpoints success 32/32 latency ms p50 44.9 p99 348.9
before traffic through owned worker termination success 30/30 latency ms p50 22.9 p99 40.5
before replacement healthy success 8/8 latency ms p50 42.7 p99 118.9
before verified frozen pin e3d23d8baefe87adfa165742812fe21aacde1ba9 ready with two worker start records
before instance restart recovered success 8/8 latency ms p50 32.8 p99 271.7
before COMPLETE
before cleanup: owned process groups remaining 0
```

## After

```text
+zsh:1> work/qa-independent-after/.venv/bin/python work/qa_last_flow.py after
preparing empty database
after verified frozen pin 7c0b3e41611173d771734ca51180375245084650 ready with two worker start records
after unassigned name on owner draft: exact email or user ID guidance
after MCP publish, directory-granted suggestion, exact invitation by email and user ID, invited recipient open/shared list, owner mine passed
after owner credential lifecycle: open 200, delete 200 with matching alias, replacement opens same draft 200
after owner Explore first and next page [12, 2] controls [(true,12),(false,null)], same fourteen rows in descending order
after MCP find returned 18 matching owned titles, List Mine retained all 19 owned documents
after five acknowledged sharing limit updates: 20/20 owner Explore reads matched policy and 20/20 owner opens returned 200
after Chrome Explore first screen 12 cards, Load more reached 14 and disappeared
after owner GET /artifact/list during admin PUT sharing limit | total 13 offset 0 narrowed row indexes (0,) | first count 12 has_more False next_offset None tail count 0 | complete ordered page and correct controls True
after owner GET /artifact/list during admin PUT sharing limit | total 13 offset 0 narrowed row indexes (12,) | first count 12 has_more False next_offset None tail count 0 | complete ordered page and correct controls True
after owner GET /artifact/list during admin PUT sharing limit | total 14 offset 0 narrowed row indexes (0,) | first count 12 has_more True next_offset 12 tail count 1 | complete ordered page and correct controls True
after owner GET /artifact/list during admin PUT sharing limit | total 26 offset 12 narrowed row indexes (14, 24) | first count 12 has_more False next_offset None tail count 0 | complete ordered page and correct controls True
after steady 2 requests/s for 120s success 240/240 latency ms p50 25.5 p99 82.6
after idle to 12-concurrent spike success 48/48 latency ms p50 159.9 p99 395.5
after verified frozen pin 7c0b3e41611173d771734ca51180375245084650 ready with two worker start records
after scale 2 instances x 2 workers alternating endpoints success 32/32 latency ms p50 57.7 p99 304.9
after traffic through owned worker termination success 30/30 latency ms p50 27.4 p99 43.9
after replacement healthy success 8/8 latency ms p50 40.3 p99 85.3
after verified frozen pin 7c0b3e41611173d771734ca51180375245084650 ready with two worker start records
after instance restart recovered success 8/8 latency ms p50 18.9 p99 142.3
after COMPLETE
after cleanup: owned process groups remaining 0

+zsh:7> work/qa-independent-after/.venv/bin/python work/qa_last_known_recipient.py after
preparing empty database
after verified frozen pin 7c0b3e41611173d771734ca51180375245084650 ready with two worker start records
after unassigned name on owner draft: exact email or user ID guidance
after MCP publish, directory-granted suggestion, exact invitation by email and user ID, invited recipient open/shared list, owner mine passed
after GET /user/filter/ui statuses | directory role 200 | limited role 403 | already-invited QA recipient: partial name gave exact-identifier guidance; confirmed share list unchanged, exact removal and reinvitation succeeded
after cleanup: owned process groups remaining 0
```
