# Performance Baseline and Verification

## Test Environment

The measurements below were collected locally against PostgreSQL 16.14 using the supplied Prisma seed data: 500,000 `Task` rows, 50,000 `Comment` rows, 10,000 users, and 5,000 projects. The HTTP measurements used the running Express server on `127.0.0.1:3000` and `curl` with `time_total`. The full query-plan output is preserved in `evidence/`, and the required visual baseline captures are in `screenshots/`.

## Schema Analysis

Before the change, the `Task` model had only its primary-key index on `id`; the `Comment` model also had only its primary-key index on `id`. The `User.email` field and the `ProjectMember(userId, projectId)` pair were unique, but neither helped the three target queries.

The slow queries filter on `Task.assignedUserId`, `Task.projectId` plus `Task.status`, and `Comment.taskId`. The first and third queries also sort by `createdAt`. These filter and sort columns had no applicable index before this assignment, so PostgreSQL used sequential scans. The baseline plans are captured as `screenshots/bottleneck1-before.png`, `screenshots/bottleneck2-before.png`, and `screenshots/bottleneck3-before.png`.

## Baseline Measurements (Before Indexes)

### Endpoint 1: `GET /api/tasks?assignedUserId=1`

The underlying query is:

```sql
SELECT * FROM "Task"
WHERE "assignedUserId" = 1
ORDER BY "createdAt" DESC
LIMIT 20;
```

The baseline plan used a **Parallel Seq Scan** on `Task`, removed approximately 166,650 rows per worker, and then sorted the matching rows. PostgreSQL reported **39.480 ms** execution time. The measured HTTP response time was **101.708 ms**.

### Endpoint 2: `GET /api/projects/1/tasks?status=IN_PROGRESS`

The underlying query is:

```sql
SELECT * FROM "Task"
WHERE "projectId" = 1 AND "status" = 'IN_PROGRESS';
```

The baseline plan used a **Parallel Seq Scan** on `Task`, removing approximately 166,658 rows per worker. PostgreSQL reported **30.880 ms** execution time. The measured HTTP response time was **32.979 ms**.

### Endpoint 3: `GET /api/tasks/100/comments`

The underlying query is:

```sql
SELECT * FROM "Comment"
WHERE "taskId" = 100
ORDER BY "createdAt" ASC;
```

The baseline plan used a **Seq Scan** on `Comment`, removing 49,999 rows to return one matching row, followed by a sort. PostgreSQL reported **5.518 ms** execution time. The measured HTTP response time was **63.333 ms**.

## Index Changes and Migration

The following composite indexes were added to `prisma/schema.prisma`:

| Model | Index | Query supported |
| --- | --- | --- |
| `Task` | `@@index([assignedUserId, createdAt])` | Filter assigned tasks and read the newest tasks first |
| `Task` | `@@index([projectId, status])` | Filter tasks by project and status together |
| `Comment` | `@@index([taskId, createdAt])` | Filter comments by task and return them chronologically |

The migration was generated and applied with `npx prisma migrate dev --name add_performance_indexes`. It is stored at `prisma/migrations/20260820105235_add_performance_indexes/migration.sql` and creates:

```sql
CREATE INDEX "Comment_taskId_createdAt_idx" ON "Comment"("taskId", "createdAt");
CREATE INDEX "Task_assignedUserId_createdAt_idx" ON "Task"("assignedUserId", "createdAt");
CREATE INDEX "Task_projectId_status_idx" ON "Task"("projectId", "status");
```

## After Measurements (Post-Index)

The same SQL statements and endpoint URLs were executed after the migration. Bottleneck 1 now uses an **Index Scan Backward** on `Task_assignedUserId_createdAt_idx`, so the database can satisfy both the filter and descending date order without a separate sort. Bottleneck 2 uses a **Bitmap Index Scan** on `Task_projectId_status_idx` followed by a bitmap heap lookup; this is an index-backed plan and is appropriate for the number of matching rows. Bottleneck 3 uses an **Index Scan** on `Comment_taskId_createdAt_idx`, which also provides the requested ascending date order.

| Endpoint | Query execution before | Query execution after | Query improvement | HTTP before | HTTP after | HTTP improvement |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `GET /api/tasks?assignedUserId=1` | 39.480 ms | 0.199 ms | 99.50% | 101.708 ms | 5.002 ms | 95.08% |
| `GET /api/projects/1/tasks?status=IN_PROGRESS` | 30.880 ms | 0.264 ms | 99.15% | 32.979 ms | 3.993 ms | 87.89% |
| `GET /api/tasks/100/comments` | 5.518 ms | 0.066 ms | 98.80% | 63.333 ms | 3.503 ms | 94.47% |

The post-index plans are preserved in `evidence/bottleneck1-after.txt`, `evidence/bottleneck2-after.txt`, and `evidence/bottleneck3-after.txt`. The HTTP timing captures are preserved in `evidence/bottleneck1-http-after.txt`, `evidence/bottleneck2-http-after.txt`, and `evidence/bottleneck3-http-after.txt`.

## Index Decision Rationale

The `assignedUserId` query has a filter followed by a date sort, so `(assignedUserId, createdAt)` places the equality predicate first and the ordering column second. This lets PostgreSQL walk the index backward and stop after the requested 20 rows.

The project query applies equality predicates to both `projectId` and `status`, so `(projectId, status)` matches the complete filter rather than indexing either column independently. PostgreSQL selected a bitmap index plan because it can efficiently collect the matching heap pages for this result set.

The comments query filters by `taskId` and sorts by `createdAt`, so `(taskId, createdAt)` supports both operations in one ordered access path. Each index is targeted at a demonstrated query shape rather than added speculatively.

## References

[1]: https://www.postgresql.org/docs/current/using-explain.html "PostgreSQL Documentation: Using EXPLAIN"
[2]: https://www.prisma.io/docs/orm/prisma-schema/data-model/indexes "Prisma Documentation: Indexes"
