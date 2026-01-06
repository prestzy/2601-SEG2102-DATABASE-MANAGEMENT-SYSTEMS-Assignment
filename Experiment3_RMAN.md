First Attempt (OS authentication)
```
rman target /

```

Output
```
Recovery Manager: Release 11.2.0.2.0 - Production on Tue Dec 30 14:33:36 2025

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-00554: initialization of internal recovery manager package failed
RMAN-04005: error from target database:
ORA-01031: insufficient privileges
```

Second Attempt (Database authentication)
```
rman target "SYSTEM/sunway"
```
```
Recovery Manager: Release 11.2.0.2.0 - Production on Tue Dec 30 14:35:44 2025

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-00554: initialization of internal recovery manager package failed
RMAN-04005: error from target database:
ORA-01031: insufficient privileges
```
