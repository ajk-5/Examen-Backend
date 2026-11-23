# Report

## 1. Room Schedule Query
Generated 100,000 test bookings using `generate_series` to check PostgreSQL performance and tested the schedule for `room-1` between 1 March and 8 March 2028.

### Test Query

Used `EXPLAIN ANALYZE` with `BUFFERS` to measure execution time and see how PostgreSQL processes the query.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM bookings
WHERE room_id = 'room-1'
  AND status = 'confirmed'
  AND start_at < '2028-03-08 00:00:00+00'
  AND end_at > '2028-03-01 00:00:00+00'
ORDER BY start_at;
```

This query uses the same filters and sorting as the measured execution plans. Both tests returned 91 rows.

### Before Adding the Index

```text
Sort  (cost=3400.46..3411.39 rows=4372 width=51) (actual time=3.700..3.703 rows=91 loops=1)
  Sort Key: start_at
  Sort Method: quicksort  Memory: 32kB
  Buffers: shared hit=1136
  ->  Seq Scan on bookings  (cost=0.00..3136.08 rows=4372 width=51) (actual time=0.873..3.693 rows=91 loops=1)
        Filter: ((start_at < '2028-03-08 00:00:00+00')
                 AND (end_at > '2028-03-01 00:00:00+00')
                 AND (room_id = 'room-1')
                 AND (status = 'confirmed'))
        Rows Removed by Filter: 99913
        Buffers: shared hit=1136
Planning Time: 0.124 ms
Execution Time: 3.713 ms
```

PostgreSQL scanned the whole table and filtered out 99,913 rows to find the 91 matching bookings.

### Index Creation

I created an index on `room_id` and `start_at`, limited to confirmed bookings.

```sql
CREATE INDEX bookings_room_start
ON bookings (room_id, start_at)
WHERE status = 'confirmed';
```

This allows PostgreSQL to find confirmed bookings for a room more efficiently.

### After Adding the Index

Ran the same query again.

```text
Sort  (cost=1655.81..1666.69 rows=4352 width=51) (actual time=0.797..0.800 rows=91 loops=1)
  Sort Key: start_at
  Sort Method: quicksort  Memory: 32kB
  Buffers: shared hit=255 read=24
  ->  Bitmap Heap Scan on bookings  (cost=145.27..1392.79 rows=4352 width=51) (actual time=0.783..0.790 rows=91 loops=1)
        Recheck Cond: ((room_id = 'room-1')
                       AND (start_at < '2028-03-08 00:00:00+00')
                       AND (status = 'confirmed'))
        Filter: (end_at > '2028-03-01 00:00:00+00')
        Rows Removed by Filter: 5526
        Heap Blocks: exact=255
        Buffers: shared hit=255 read=24
        ->  Bitmap Index Scan on bookings_room_start
              (cost=0.00..144.18 rows=5576 width=0)
              (actual time=0.341..0.341 rows=5617 loops=1)
              Index Cond: ((room_id = 'room-1')
                           AND (start_at < '2028-03-08 00:00:00+00'))
              Buffers: shared read=24
Planning Time: 0.228 ms
Execution Time: 0.813 ms
```

PostgreSQL now uses the index instead of scanning the whole table.

| Result | Before Index | After Index |
|---|---:|---:|
| Execution time | 3.713 ms | 0.813 ms |
| Returned rows | 91 | 91 |
| Main scan | Sequential Scan | Bitmap Index Scan |
| Data pages accessed | 1,136 | 279 |

The query became about **4.6 times faster** on my machine. Execution times may vary, but the results confirm that PostgreSQL uses the index and reads fewer pages.

## 2. PostgreSQL and Valkey

I use PostgreSQL to store rooms, members, and bookings. It provides reliable storage, foreign keys, transactions, booking overlap protection, and backups.

Valkey is only used to cache room schedules and reduce repeated SQL queries.

The cache key contains the room ID, requested dates, and room version:

```text
room-schedule:<roomId>:v<version>:<from>:<to>
```

Cache entries expire after **60 seconds**. When a booking is created or cancelled, the room version changes. The next request uses a new cache key and gets updated data from PostgreSQL.

If Valkey is unavailable, the API continues using PostgreSQL directly.

I chose PostgreSQL for bookings because they need reliable storage and relational checks. Valkey is more useful for temporary cached data in this project.

## 3. Backup and Restore

I created a PostgreSQL backup in custom format using `backup.sh`.

Then restored it into a separate database named `studio_riff_restore` using `restore.sh`.

After the restoration, I compared the records in both databases.

| Database | Rooms | Members | Bookings |
|---|---:|---:|---:|
| `studio_riff` | 4 | 3 | 4 |
| `studio_riff_restore` | 4 | 3 | 4 |

Both databases contain the same number of records. This confirms that the expected record counts were restored successfully.

### Recovery Objectives

For this small association, I chose the following objectives:

- **RPO: 24 hours.** One daily backup is sufficient. In the worst case, up to one day of bookings may need to be entered again.
- **RTO: 1 hour.** The goal is to restart Docker, restore PostgreSQL, and check the API within one hour.
- **Retention: 30 days.** Daily backups are kept for one month to allow recovery from errors without using too much storage.

These objectives are suitable for a small project. The restoration test shows that the backup can be restored, but a complete recovery test is needed to confirm the one-hour RTO.