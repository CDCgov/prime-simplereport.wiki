# My database is running slow, and I think queries are the issue

That is a bummer, but it happens. You'll get through this. We've set up a few things to help you get some data to act on.

**Please read the entirety of this doc and any comments in the linked file. Head on over to [this file](https://github.com/CDCgov/prime-simplereport/blob/main/ops/services/postgres_db/investigation.tf) in your IDE. You can turn on the settings by following the instructions in each configuration block.**

# log_min_duration_statement

This is a straightforward logging option made for logging slow queries. It can be used to determine which queries are taking a long time; that may be enough information to work from. If you find a slow query that runs often, you could optimize it.

```
AzureDiagnostics
| where ResourceProvider =="MICROSOFT.DBFORPOSTGRESQL" 
| where Category == "PostgreSQLLogs"
| where Message contains "duration:"
```

# pg_stat_statements

This is an extension used to gather in-depth data about our queries. We can uncover which queries may be hogging memory, CPU, and I/O using this. We can also use it to find efficient queries, but perhaps it runs often, adding load. This can help narrow down problem areas. 

## PG_STAT_STATEMENTS provides a means for tracking execution statistics of all SQL statements executed by a server.
- See documentation for usage details: https://www.postgresql.org/docs/current/pgstatstatements.html

## Some potentially valuable queries for finding what has the most impact on our system. (if you write or run a query that you've found to be helpful, please add it to the list)

### Top 10 I/O intensive queries:
- `select userid::regrole, dbid, query from pg_stat_statements order by (blk_read_time+blk_write_time)/calls desc limit 10;`

### Top 10 time-consuming queries:
- `select userid::regrole, dbid, mean_exec_time, query from pg_stat_statements order by mean_exec_time desc limit 10;`

### Top 10 response-time outliers:
- `select userid::regrole, dbid, stddev_exec_time, query from pg_stat_statements order by stddev_exec_time desc limit 10;`

### Top 10 queries by memory usage:
- `select userid::regrole, dbid, query from pg_stat_statements order by (shared_blks_hit+shared_blks_dirtied) desc limit 10;`
