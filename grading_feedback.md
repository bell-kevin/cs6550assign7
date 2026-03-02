# Assignment 7 (Query Processing) — Unofficial Grade Estimate

## Test setup summary
I reproduced the environment with PostgreSQL 16, loaded `DDL.sql` and `largeRelationsInsertFile.sql`, and ran `ANALYZE` before checking plans. I also created synthetic tables for Questions 3 and 4 at the required sizes.

Key observed base counts:
- `student`: 2,000
- `takes`: 30,000
- `section`: 100
- `time_slot`: 20

## Rubric-less scoring estimate (best-effort)
Because no official rubric exists, I scored each question by:
1. Whether the predicted join/search strategy is technically plausible for PostgreSQL.
2. Whether the explanation aligns with optimizer behavior.
3. Whether reported plan shape matches what was observed under default settings.

### Q1 (estimated **10/20**)
- Your answer says the estimated plan is **Merge Join** with index scans and no sort step.
- In my default PostgreSQL 16 run, the estimated plan was **Hash Join** with sequential scans.
- Your conceptual statement about “no explicit sort needed when index order already satisfies merge join” is correct in principle.
- However, the reported concrete plan shape appears environment-dependent and did not reproduce under default planner settings.

### Q2 (estimated **20/20**)
- No-index case: Seq Scan on `student` by `name='Fonseca'`, then join to `takes` using `takes_pkey` probing (nested loop + bitmap heap/index scan) — reproduced.
- With non-clustered index on `student(name)`: access path switches to Index Scan on `student`; join remains nested loop — reproduced.
- Your A1/A5 mapping and interpretation are consistent with expected textbook strategy naming.

### Q3 (estimated **16/20**)
- You reported **Merge Join** after sorts for large varchar tables without indexes.
- In my run, planner chose **Parallel Hash Join** (no sort nodes).
- Your caveat that hash join is also a common candidate is good and shows awareness of cost-based variability.
- Still, final definitive statement (“merge join is chosen in this run”) was not reproducible in my default test.

### Q4 (estimated **20/20**)
- You predicted **Hash Join** for tiny int tables, no indexes, equijoin.
- Reproduced exactly; explanation is solid.

### Q5 (estimated **20/20**)
- You identified two **Hash Join** operations:
  1. `takes` ⋈ `section` (4-column equality predicate)
  2. intermediate ⋈ `time_slot` on `time_slot_id`
- Reproduced exactly in default run and explanation is strong.

## Estimated total: **86/100**

## Why not higher?
The main deduction is reproducibility mismatch on Q1 and Q3 under default PostgreSQL settings. Your reasoning quality is generally very good, but those two questions present specific observed plan shapes that are sensitive to data distribution, statistics, and planner cost settings; your submitted “observed” outputs did not match my default reproduction.

## How to improve to likely 95–100
- For any plan claim, include:
  - PostgreSQL version
  - key planner settings (`show all` subset or at least `enable_hashjoin`, `enable_mergejoin`, `random_page_cost`, `effective_cache_size`)
  - `EXPLAIN` output snippet
- Explicitly note: “plan may vary by environment; this is what I observed with settings X.”
- For Q1/Q3, include one sentence explaining alternative valid plans and why planner might switch.
