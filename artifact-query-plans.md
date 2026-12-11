# Artifact listing query plans

PostgreSQL 16.15 ran the Prisma page queries from LiteLLM commit `7c0b3e41611173d771734ca51180375245084650` against a disposable, synthetic dataset. The SQL timing covers the page selection. The HTTP timing includes authentication, related reads, final visibility checks, and response parsing on the same host.

## Workload

200,000 artifacts from 50,000 owners, 50,000 artifact shares, 1,000 teams, 100 organizations, and 55,000 organization memberships. Ten percent of the artifacts were shared with everyone, twenty percent had team visibility, and the rest were private. One in ten owners belonged to two organizations. Some teams and artifacts had no organization or team respectively.

After loading the data, I ran `ANALYZE` and requested the first page three times for each scope through `GET /artifact/list`. I repeated those requests after adding two organization limits and one override each at team, owner, and artifact level. Each request used the same internal-user identity. The database was locally seeded and already warm. The figures are illustrative and cover the stated mix of limits.

PostgreSQL captured the executed Prisma statements with `auto_explain.log_analyze=on`, `auto_explain.log_buffers=on`, `auto_explain.log_timing=off`, and JSON output. These are the executed plans corresponding to `EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)`. Per-node clock instrumentation was off. The table reports PostgreSQL’s duration and the observed HTTP elapsed time for each request. Buffers and trees below are from the third execution of each query.

| Rules | Scope | SQL execution times (ms) | HTTP elapsed times (ms) | SQL rows including lookahead | Shared blocks hit / read | Temp blocks read / written |
|---|---|---:|---:|---:|---:|---:|
| default | explore | 9.60, 6.87, 6.91 | 51.01, 22.77, 22.94 | 13 | 2786 / 0 | 0 / 0 |
| default | shared | 11.41, 11.19, 11.68 | 32.46, 30.73, 31.86 | 101 | 3399 / 0 | 0 / 0 |
| default | accessible | 12.62, 12.32, 12.58 | 33.96, 34.01, 34.00 | 101 | 3399 / 0 | 0 / 0 |
| nested | explore | 19.36, 18.02, 17.85 | 39.85, 36.89, 35.80 | 13 | 4482 / 0 | 0 / 0 |
| nested | shared | 18.12, 17.77, 16.02 | 40.90, 41.68, 38.91 | 101 | 5980 / 0 | 0 / 0 |
| nested | accessible | 50.13, 47.84, 49.38 | 80.85, 80.97, 81.21 | 101 | 12804 / 0 | 0 / 0 |

## Index coverage

PostgreSQL used the artifact-share user index for Shared and Accessible. For Explore under the nested limits it used the team primary key and an index-only scan on the user primary key. The organization membership primary key starts with `user_id`. An organization-only predicate cannot seek on that leading column. The planner chose sequential scans on membership rows for these organization rules. With the broader Accessible predicate it also scanned users and teams.

Every measured plan scanned artifact rows and sorted the matches. The artifact schema has single-column owner and team indexes. It has no composite index covering visibility and creation order for Explore. Accessible had the largest measured increase with these five limits. These plans do not measure the maximum supported rule count, cold storage, or production latency.

## Plan trees

Each line gives the operator, relation or index when applicable, actual rows per loop, loop count, and shared hit/read blocks. Parent buffer counts include their children. Plans omit SQL literals and aliases.

### Default explore

```text
Limit   rows=13 loops=1 shared=2786/0
  Gather Merge   rows=13 loops=1 shared=2786/0
    Sort top-N heapsort  rows=10 loops=2 shared=2786/0
      Seq Scan LiteLLM_ArtifactTable  rows=10000 loops=2 shared=2741/0
```

### Default shared

```text
Limit   rows=101 loops=1 shared=3399/0
  Gather Merge   rows=101 loops=1 shared=3399/0
    Sort top-N heapsort  rows=77 loops=2 shared=3399/0
      Seq Scan LiteLLM_ArtifactTable  rows=250 loops=2 shared=3384/0
        Bitmap Heap Scan LiteLLM_ArtifactShareTable  rows=500 loops=2 shared=643/0
          Bitmap Index Scan LiteLLM_ArtifactShareTable_user_id_idx  rows=500 loops=2 shared=5/0
```

### Default accessible

```text
Limit   rows=101 loops=1 shared=3399/0
  Gather Merge   rows=101 loops=1 shared=3399/0
    Sort top-N heapsort  rows=78 loops=2 shared=3399/0
      Seq Scan LiteLLM_ArtifactTable  rows=10000 loops=2 shared=3384/0
        Bitmap Heap Scan LiteLLM_ArtifactShareTable  rows=500 loops=2 shared=643/0
          Bitmap Index Scan LiteLLM_ArtifactShareTable_user_id_idx  rows=500 loops=2 shared=5/0
```

### Nested explore

```text
Limit   rows=13 loops=1 shared=4482/0
  Nested Loop   rows=13 loops=1 shared=4482/0
    Nested Loop   rows=14 loops=1 shared=2884/0
      Nested Loop   rows=14 loops=1 shared=2828/0
        Nested Loop   rows=14 loops=1 shared=2807/0
          Gather Merge   rows=14 loops=1 shared=2786/0
            Sort quicksort  rows=307 loops=2 shared=2786/0
              Seq Scan LiteLLM_ArtifactTable  rows=10000 loops=2 shared=2741/0
          Memoize   rows=0 loops=14 shared=21/0
            Index Scan LiteLLM_TeamTable LiteLLM_TeamTable_pkey  rows=1 loops=8 shared=21/0
        Memoize   rows=0 loops=14 shared=21/0
          Index Scan LiteLLM_TeamTable LiteLLM_TeamTable_pkey  rows=1 loops=8 shared=21/0
      Memoize   rows=1 loops=14 shared=56/0
        Index Only Scan LiteLLM_UserTable LiteLLM_UserTable_pkey  rows=1 loops=14 shared=56/0
    Index Only Scan LiteLLM_UserTable LiteLLM_UserTable_pkey  rows=1 loops=14 shared=56/0
    Seq Scan LiteLLM_OrganizationMembership  rows=500 loops=1 shared=514/0
    Seq Scan LiteLLM_OrganizationMembership  rows=54500 loops=1 shared=514/0
    Seq Scan LiteLLM_OrganizationMembership  rows=1000 loops=1 shared=514/0
    Seq Scan LiteLLM_OrganizationMembership  rows=0 loops=0 shared=0/0
```

### Nested shared

```text
Limit   rows=101 loops=1 shared=5980/0
  Gather Merge   rows=101 loops=1 shared=5980/0
    Sort top-N heapsort  rows=71 loops=2 shared=5980/0
      Hash Join   rows=250 loops=2 shared=5965/0
        Hash Join   rows=250 loops=2 shared=3503/0
          Hash Join   rows=250 loops=2 shared=3453/0
            Seq Scan LiteLLM_ArtifactTable  rows=250 loops=2 shared=3384/0
              Bitmap Heap Scan LiteLLM_ArtifactShareTable  rows=500 loops=10 shared=3214/0
                Bitmap Index Scan LiteLLM_ArtifactShareTable_user_id_idx  rows=500 loops=10 shared=24/0
            Hash   rows=1000 loops=2 shared=50/0
              Seq Scan LiteLLM_TeamTable  rows=1000 loops=2 shared=50/0
          Hash   rows=1000 loops=2 shared=50/0
            Seq Scan LiteLLM_TeamTable  rows=1000 loops=2 shared=50/0
        Hash   rows=50003 loops=2 shared=1820/0
          Seq Scan LiteLLM_UserTable  rows=50003 loops=2 shared=1820/0
        Seq Scan LiteLLM_OrganizationMembership  rows=0 loops=0 shared=0/0
        Seq Scan LiteLLM_OrganizationMembership  rows=0 loops=0 shared=0/0
```

### Nested accessible

```text
Limit   rows=101 loops=1 shared=12804/0
  Gather Merge   rows=101 loops=1 shared=12804/0
    Sort top-N heapsort  rows=78 loops=2 shared=12804/0
      Hash Join   rows=9250 loops=2 shared=12789/0
        Hash Join   rows=10000 loops=2 shared=7243/0
          Hash Join   rows=10000 loops=2 shared=5423/0
            Hash Join   rows=10000 loops=2 shared=5373/0
              Hash Join   rows=10000 loops=2 shared=5323/0
                Hash Join   rows=10000 loops=2 shared=3503/0
                  Hash Join   rows=10000 loops=2 shared=3453/0
                    Seq Scan LiteLLM_ArtifactTable  rows=10000 loops=2 shared=3384/0
                      Bitmap Heap Scan LiteLLM_ArtifactShareTable  rows=500 loops=10 shared=3214/0
                        Bitmap Index Scan LiteLLM_ArtifactShareTable_user_id_idx  rows=500 loops=10 shared=24/0
                    Hash   rows=1000 loops=2 shared=50/0
                      Seq Scan LiteLLM_TeamTable  rows=1000 loops=2 shared=50/0
                  Hash   rows=1000 loops=2 shared=50/0
                    Seq Scan LiteLLM_TeamTable  rows=1000 loops=2 shared=50/0
                Hash   rows=50003 loops=2 shared=1820/0
                  Seq Scan LiteLLM_UserTable  rows=50003 loops=2 shared=1820/0
              Hash   rows=1000 loops=2 shared=50/0
                Seq Scan LiteLLM_TeamTable  rows=1000 loops=2 shared=50/0
            Hash   rows=1000 loops=2 shared=50/0
              Seq Scan LiteLLM_TeamTable  rows=1000 loops=2 shared=50/0
          Hash   rows=50003 loops=2 shared=1820/0
            Seq Scan LiteLLM_UserTable  rows=50003 loops=2 shared=1820/0
        Hash   rows=50003 loops=2 shared=1820/0
          Seq Scan LiteLLM_UserTable  rows=50003 loops=2 shared=1820/0
        Seq Scan LiteLLM_OrganizationMembership  rows=0 loops=0 shared=0/0
        Seq Scan LiteLLM_OrganizationMembership  rows=0 loops=0 shared=0/0
        Seq Scan LiteLLM_OrganizationMembership  rows=500 loops=2 shared=1028/0
        Seq Scan LiteLLM_OrganizationMembership  rows=54500 loops=2 shared=1028/0
        Seq Scan LiteLLM_OrganizationMembership  rows=1000 loops=2 shared=1028/0
        Seq Scan LiteLLM_OrganizationMembership  rows=0 loops=0 shared=0/0
```
