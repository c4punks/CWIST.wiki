# ORM

*Headers:* `<cwist/core/orm/orm.h>`, `<cwist/core/orm/orm_socket.h>`

The ORM builds SQL from cJSON objects and sends it over a **SQL socket**: a
Unix socket pair whose other end is served by a worker thread that owns the
SQLite connection. The ORM itself never includes `sqlite3.h`.

```c
#include <cwist/core/orm/orm.h>
#include <cwist/core/orm/orm_socket.h>

int fd = cwist_db_transfer_sqlite_to_socket("app.db");   /* starts the SQL worker */
cwist_orm_t *orm = cwist_orm_open_socket(fd);            /* takes ownership of fd */
cwist_orm_immediate_commit(true);                        /* autocommit writes */

cwist_orm_exec(orm, "CREATE TABLE IF NOT EXISTS users(id INTEGER PRIMARY KEY, name TEXT, age INT)");

cJSON *row = cJSON_Parse("{\"name\":\"Alice\",\"age\":30}");
cwist_orm_insert(orm, "users", row);
cJSON_Delete(row);

long long id;
cwist_orm_select_one(orm, "users", "max(id)", NULL, &id);

int age;
cwist_orm_select_one(orm, "users", "age", "id = 1", &age);   /* typed by &age */

cJSON *all = NULL;
cwist_orm_select(orm, "users", "*", NULL, &all);
cJSON_Delete(all);

cwist_orm_close_socket(orm);
```

## Safety

Values inside the cJSON `data` objects are escaped, and table and column names
in the high-level helpers are quoted. **Raw SQL arguments are not**: `sql` in
`cwist_orm_exec()` / `cwist_orm_query()`, every `where_clause`, and the
`columns` list of `cwist_orm_select()` are inserted verbatim. Never build them
from untrusted input.

The descriptor returned by `cwist_db_transfer_sqlite_to_socket()` is full
access to the database: the worker executes whatever SQL it receives. Keep it
inside the process; do not pass it to other processes (both ends are
close-on-exec).

## Transactions

By default writes are not committed automatically: wrap them with
`cwist_orm_commit()` / `cwist_orm_rollback()`. `cwist_orm_immediate_commit(true)`
appends a `COMMIT` after every write instead (process-wide setting). An open
transaction is rolled back when the session closes.

## API

| Function | Description |
|---|---|
| `int cwist_db_transfer_sqlite_to_socket(const char *path)` | Open SQLite behind a socket pair and return the client end (`-1` with `errno` on failure). |
| `cwist_orm_t *cwist_orm_open_socket(int fd)` / `void cwist_orm_close_socket(cwist_orm_t *orm)` | ORM session over a SQL socket. |
| `void cwist_orm_use_dialect(cwist_orm_t *orm, cwist_orm_dialect_t d)` | SQL dialect for generated statements: `CWIST_ORM_SQLITE` (default), `_POSTGRES`, `_MYSQL`, `_MARIADB` (quoting, boolean literals). |
| `void cwist_orm_immediate_commit(bool enable)` | Autocommit mode. |
| `cwist_orm_commit(orm)` / `cwist_orm_rollback(orm)` | End the transaction (no effect in autocommit mode). |
| `cwist_error_t cwist_orm_exec(orm, sql)` | Statement without rows. |
| `cwist_error_t cwist_orm_query(orm, sql, &result)` | `SELECT`; `result` is a cJSON array of objects (`cJSON_Delete()` it). |
| `cwist_orm_insert(orm, table, data)` | `INSERT` from a JSON object; nested objects and arrays are stored as JSON text. |
| `cwist_orm_update(orm, table, data, where_clause)` | `UPDATE`; `NULL` where updates every row. |
| `cwist_orm_delete(orm, table, where_clause)` | `DELETE`; `NULL` deletes every row. |
| `cwist_orm_select(orm, table, columns, where_clause, &result)` | `SELECT columns FROM table [WHERE ...]`. |
| `cwist_orm_insert_r(orm, table, data, returning_col, &out)` | `INSERT ... RETURNING`; `out` may be `int *`, `long *`, `long long *` or `cJSON **` (`_Generic`). Known issue: on the current build the row is inserted but the call returns `CWIST_ERROR_PROTOCOL` and leaves `out` unset (measured with SQLite through the SQL socket); read the key back with `cwist_orm_select_one()` until this is fixed. |
| `cwist_orm_select_one(orm, table, column, where, &out)` | First cell of `SELECT column ... LIMIT 1` into `int *`, `long *`, `long long *`, `double *`, `char **` or `cJSON **`; free `char *` and `cJSON *` results. |

Errors come back as INT16 `cwist_error_t` values (`CWIST_ERROR_IO` on socket
failure, `CWIST_ERROR_PROTOCOL` on a malformed reply). Tutorial 26 uses the
generic helpers.
