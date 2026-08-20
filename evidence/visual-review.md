# Visual Review

The baseline screenshot is readable at full resolution and clearly shows a `Parallel Seq Scan` on `Task`, a filter on `assignedUserId`, and 39.480 ms execution time. The post-index screenshot is readable and clearly shows `Index Scan Backward using "Task_assignedUserId_createdAt_idx"`, the index condition, and 0.199 ms execution time. Both images use a high-contrast dark terminal-style layout with a clear title bar and are suitable for the walkthrough video.
