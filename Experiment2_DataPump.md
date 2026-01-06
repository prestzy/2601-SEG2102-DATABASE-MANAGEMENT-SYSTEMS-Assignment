1. Check Initial Data
```
SELECT COUNT(*) AS rows_before
FROM books;
```
```
SELECT ROUND(SUM(price), 2) AS sum_before
FROM books;
```

2. Logical Backup using Data Pump Export (Shell)
```
expdp username/password TABLES=books DIRECTORY=DATA_PUMP_DIR \
DUMPFILE=books_exp.dmp LOGFILE=books_exp.log
```

```
Username: SYSTEM
Password:

UDE-28002: operation generated ORACLE error 28002
ORA-28002: the password will expire within 7 days

Connected to: Oracle Database 11g Express Edition Release 11.2.0.2.0 - 64bit Production

Starting "SYSTEM"."SYS_EXPORT_TABLE_01": SYSTEM/******** TABLES=books DIRECTORY=DATA_PUMP_DIR DUMPFILE=books_exp.dmp LOGFILE=books_exp.log

Estimate in progress using BLOCKS method.
Processing object type TABLE_EXPORT/TABLE/TABLE_DATA
Processing object type TABLE_EXPORT/TABLE/TABLE
Processing object type TABLE_EXPORT/TABLE/PRE_TABLE_ACTION
Processing object type TABLE_EXPORT/TABLE/INDEX/INDEX
Processing object type TABLE_EXPORT/TABLE/CONSTRAINT/CONSTRAINT
Processing object type TABLE_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS

. . exported "SYSTEM"."BOOKS" 54.48 KB 1000 rows

Master table "SYSTEM"."SYS_EXPORT_TABLE_01" successfully loaded/unloaded

Dump file set for SYSTEM.SYS_EXPORT_TABLE_01 is:
  C:\ORACLEXE\APP\ORACLE\ADMIN\XE\DPDUMP\BOOKS_EXP.DMP

Job "SYSTEM"."SYS_EXPORT_TABLE_01" successfully completed at 13:49:21
```

3. Failure Simulation
```
DROP TABLE books;
```
```
SELECT COUNT(*) FROM books;
```

4. Recovery Start Time
```
SELECT SYSTIMESTAMP AS recovery_start
FROM dual;
```

5. Data Pump Recovery Execution (Shell)
```
impdp SYSTEM/sunway TABLES=books DIRECTORY=DATA_PUMP_DIR \
DUMPFILE=books_exp.dmp LOGFILE=books_imp.log
```

```
Import: Release 11.2.0.2.0 - Production on Tue Dec 30 14:06:59 2025

UDI-28002: operation generated ORACLE error 28002
ORA-28002: the password will expire within 7 days

Connected to: Oracle Database 11g Express Edition Release 11.2.0.2.0 - 64bit Production

Master table "SYSTEM"."SYS_IMPORT_TABLE_01" successfully loaded/unloaded

Starting "SYSTEM"."SYS_IMPORT_TABLE_01": SYSTEM/******** TABLES=books DIRECTORY=DATA_PUMP_DIR DUMPFILE=books_exp.dmp LOGFILE=books_imp.log

Processing object type TABLE_EXPORT/TABLE/TABLE
Processing object type TABLE_EXPORT/TABLE/TABLE_DATA
. . imported "SYSTEM"."BOOKS" 54.48 KB 1000 rows
Processing object type TABLE_EXPORT/TABLE/INDEX/INDEX
Processing object type TABLE_EXPORT/CONSTRAINT/CONSTRAINT
Processing object type TABLE_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS

Job "SYSTEM"."SYS_IMPORT_TABLE_01" successfully completed
```

6. Recovery End Time Capture
```
SELECT SYSTIMESTAMP AS recovery_end
FROM dual;
```

7. Post Recovery Validation
```
SELECT COUNT(*) AS rows_after
FROM books;
```
```
SELECT ROUND(SUM(price), 2) AS sum_after
FROM books;
```

8. Calculate Execution Time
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