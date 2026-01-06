1. Check Initial Data
```
SELECT COUNT(*) AS rows_before
FROM books;
```
```
SELECT ROUND(SUM(price), 2) AS sum_before
FROM books;
```

2. Failure Simulation
```
DELETE FROM books;
```
```
Commit;
```
```
SELECT COUNT(*)
FROM books;
```

3. Recovery Start Time Capture
```
SELECT SYSTIMESTAMP AS recovery_start
FROM dual;
```

4. Flashback Recovery Execution
```
INSERT INTO books
SELECT *
FROM books AS OF TIMESTAMP (SYSTIMESTAMP - INTERVAL '2' MINUTE);
```
```
Commit;
```

5. Recovery End Time Capture
```
SELECT SYSTIMESTAMP AS recovery_end
FROM dual;
```

6. Calculate Execution Time
```
SELECT
    EXTRACT(DAY FROM diff) * 86400 +
    EXTRACT(HOUR FROM diff) * 3600 +
    EXTRACT(MINUTE FROM diff) * 60 +
    EXTRACT(SECOND FROM diff) AS recovery_time_seconds
FROM (
    SELECT
        end_ts - start_ts AS diff
    FROM (
        SELECT
            TIMESTAMP '<START TIME>' AS start_ts,
            TIMESTAMP '<END TIME>' AS end_ts
        FROM dual
    )
);
```

7. Post Validation
```
SELECT COUNT(*) AS rows_after
FROM books;
```
```
SELECT ROUND(SUM(price), 2) AS sum_after
FROM books;
```