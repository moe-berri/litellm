# Artifact directory and sharing checks

Independent QA compared the merge base and PR head on disposable gateways with identical synthetic users and owned artifacts. Each had two proxy workers, PostgreSQL, and Redis. The directory policy applies independently of the caller’s right to manage existing artifact invitations. Each partial removal below refers to an invitation already listed on the caller’s own artifact.

## Merge base

```text
+zsh:1> work/qa-independent-before/.venv/bin/python work/qa-directory-flow.py before
preparing empty database
before verified frozen pin e3d23d8baefe87adfa165742812fe21aacde1ba9 ready with two worker start records
before default policy | owner directory self check 200; MCP published; invited by exact email; directory-authorized add suggested the existing recipient and changed nothing
before key-limited owner | partial removal offered only the already-listed invite; sharing list retained one entry; exact removal by ID returned zero; exact reinvite by email returned one; recipient opened and listed shared draft
before GET /artifact/list Explore: visible rows on two pages 11 2 ; 13 owned eligible pages in order; numeric continuation 12, final continuation null
before verified frozen pin e3d23d8baefe87adfa165742812fe21aacde1ba9 ready with two worker start records
before gateway allowlist | owner inspected current invites; partial removal named the sole current invite without changing it; exact removal, email reinvite, idempotent ID invite, and recipient open all passed
before steady 2 requests/s for 120s success 240/240 latency ms p50 39.6 p99 339.7
before idle to 12-concurrent spike success 48/48 latency ms p50 79.8 p99 552.9
before 2 instances x 2 workers, alternating directory settings success 32/32 latency ms p50 52.2 p99 137.8
before owned worker termination success 30/30 latency ms p50 20.9 p99 42.6
before replacement healthy success 8/8 latency ms p50 29.4 p99 44.8
before verified frozen pin e3d23d8baefe87adfa165742812fe21aacde1ba9 ready with two worker start records
before instance restart recovered success 8/8 latency ms p50 25.8 p99 145.5
before COMPLETE
before cleanup: owned process groups remaining 0
```

## PR head

```text
+zsh:1> work/qa-independent-after/.venv/bin/python work/qa-directory-flow.py after
preparing empty database
after verified frozen pin 0c5bc956bdaaea1c105c4da434ab38d785634f8c ready with two worker start records
after default policy | owner directory self check 200; MCP published; invited by exact email; directory-authorized add suggested the existing recipient and changed nothing
after key-limited owner | partial removal offered only the already-listed invite; sharing list retained one entry; exact removal by ID returned zero; exact reinvite by email returned one; recipient opened and listed shared draft
after key restriction | owner self-directory request 403; partial add of existing invite returned exact-identifier guidance; share list unchanged
after GET /artifact/list Explore: visible rows on two pages 12 1 ; 13 owned eligible pages in order; numeric continuation 12, final continuation null
after verified frozen pin 0c5bc956bdaaea1c105c4da434ab38d785634f8c ready with two worker start records
after gateway allowlist | owner inspected current invites; partial removal named the sole current invite without changing it; exact removal, email reinvite, idempotent ID invite, and recipient open all passed
after gateway allowlist | owner self-directory request 403; same otherwise directory-capable owner received only exact email/ID guidance for partial add; share list unchanged
after gateway allowlist | ordinary new draft and exact invitation passed while directory route excluded
after steady 2 requests/s for 120s success 240/240 latency ms p50 40.3 p99 344.4
after idle to 12-concurrent spike success 48/48 latency ms p50 97.6 p99 463.0
after 2 instances x 2 workers, alternating directory settings success 32/32 latency ms p50 52.1 p99 148.1
after owned worker termination success 30/30 latency ms p50 22.3 p99 43.4
after replacement healthy success 8/8 latency ms p50 25.2 p99 43.9
after verified frozen pin 0c5bc956bdaaea1c105c4da434ab38d785634f8c ready with two worker start records
after instance restart recovered success 8/8 latency ms p50 24.2 p99 37.6
after COMPLETE
after cleanup: owned process groups remaining 0
```

## Focused tests on the PR head

```text
+zsh:12> python3 work/qa-directory-unit.py
$ work/qa-independent-after/.venv/bin/python -m pytest --noconftest -p no:cacheprovider -q --disable-warnings tests/unit/proxy/artifacts/test_service.py tests/unit/proxy/artifacts/test_limits.py tests/unit/proxy/mcp_server/test_artifact_tools.py
375 passed, 7 warnings in 17.60s
```

The merge-base comparison for a restricted partial add comes from the sharing call path in the committed source. The baseline live run exercised authorized directory suggestions and management of an existing invitation. QA also tested restricted partial adds on the fixed revision. The proxy-wide route allowlist was exercised live. The licensed admin-only configuration was covered by focused tests for both a regular owner and a proxy admin.
