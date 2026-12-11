# Independent artifact QA

The following output comes from the local synthetic before and after runs on December 11, 2026. The test signed in to each disposable gateway, exercised owned documents through MCP and HTTP, and drove Explore in Chrome. Both instances used PostgreSQL and Redis. All identities and documents were created for these runs. The command lines are relative to the QA workspace.

## Before

```text
2026-12-11 21:42:32 UTC
+zsh:1> work/qa-final-client/bin/python work/qa_final_flow.py before
preparing empty database
before verified frozen pin e3d23d8baefe87adfa165742812fe21aacde1ba9 ready with two worker start records
before unassigned name on owner draft: matches nobody guidance
before MCP publish, directory-granted suggestion, exact invitation by email and user ID, invited recipient open/shared list, owner mine passed
before owner credential lifecycle: open 200, delete 200 with matching alias, replacement opens same draft 200
before owner Explore first and next page [10, 4] controls [(true,12),(false,null)], same fourteen rows in descending order
before MCP find returned 18 matching owned titles, List Mine retained all 19 owned documents
before five acknowledged sharing limit updates: 20/20 owner Explore reads matched policy and 20/20 owner opens returned 200
before Chrome Explore first screen 10 cards, Load more reached 14 and disappeared
before steady 2 requests/s for 120s success 240/240 latency ms p50 26.6 p99 48.4
before idle to 12-concurrent spike success 48/48 latency ms p50 115.8 p99 313.2
before verified frozen pin e3d23d8baefe87adfa165742812fe21aacde1ba9 ready with two worker start records
before scale 2 instances x 2 workers alternating endpoints success 32/32 latency ms p50 65.0 p99 274.9
before traffic through owned worker termination success 30/30 latency ms p50 22.3 p99 37.3
before replacement healthy success 8/8 latency ms p50 22.6 p99 33.6
before verified frozen pin e3d23d8baefe87adfa165742812fe21aacde1ba9 ready with two worker start records
before instance restart recovered success 8/8 latency ms p50 23.2 p99 171.5
before COMPLETE
before cleanup: owned process groups remaining 0
```

## After

```text
2026-12-11 21:42:32 UTC
+zsh:1> work/qa-final-client/bin/python work/qa_final_flow.py after
preparing empty database
after verified frozen pin 43d5a52951ad6494f8527b0af9cb2bd3b591ded0 ready with two worker start records
after unassigned name on owner draft: exact email or user ID guidance
after MCP publish, directory-granted suggestion, exact invitation by email and user ID, invited recipient open/shared list, owner mine passed
after owner credential lifecycle: open 200, delete 200 with matching alias, replacement opens same draft 200
after owner Explore first and next page [12, 2] controls [(true,12),(false,null)], same fourteen rows in descending order
after MCP find returned 18 matching owned titles, List Mine retained all 19 owned documents
after five acknowledged sharing limit updates: 20/20 owner Explore reads matched policy and 20/20 owner opens returned 200
after Chrome Explore first screen 12 cards, Load more reached 14 and disappeared
after steady 2 requests/s for 120s success 240/240 latency ms p50 26.7 p99 49.8
after idle to 12-concurrent spike success 48/48 latency ms p50 129.5 p99 323.9
after verified frozen pin 43d5a52951ad6494f8527b0af9cb2bd3b591ded0 ready with two worker start records
after scale 2 instances x 2 workers alternating endpoints success 32/32 latency ms p50 60.3 p99 282.3
after traffic through owned worker termination success 30/30 latency ms p50 21.9 p99 38.6
after replacement healthy success 8/8 latency ms p50 24.0 p99 45.2
after verified frozen pin 43d5a52951ad6494f8527b0af9cb2bd3b591ded0 ready with two worker start records
after instance restart recovered success 8/8 latency ms p50 23.3 p99 169.0
after COMPLETE
after cleanup: owned process groups remaining 0
```
