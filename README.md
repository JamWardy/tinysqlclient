# tinysqlclient

A Python client for the TinySQL server, as psycopg is for Postgres. The shop's services use it to talk to their database.

- A project of its own: it needs only Python's `socket` and `struct`.
- Follows the parts of PEP 249 (DB-API 2.0, Python's standard database interface) that the services use, as sqlite3 and psycopg do.
- Detail is in [DESIGN.md](DESIGN.md).

## Example

```python
import tinysqlclient

conn = tinysqlclient.connect()          # 127.0.0.1:5480
cur = conn.cursor()
cur.execute("SELECT name FROM users WHERE id = ?;", (7,))
print(cur.fetchone())

with conn.transaction():                # BEGIN ... COMMIT, or ROLLBACK on error
    cur.execute("INSERT INTO orders VALUES (?, ?);", (1, "abc"))
```

- Parameters are `?` (`paramstyle = "qmark"`).
- Statements end in `;`; the client sends the SQL unchanged.

## End to end

`cur.execute(sql, params)` hands the statement to its connection's `_run`. If the connection has no socket, `_run` opens a TCP one to the server first. `protocol.encode_query` packs the statement into one `'Q'` message:

- a type byte and a 4-byte length;
- the SQL, as UTF-8;
- each parameter, as a type byte and its bytes: 8 for an `INT`, or a length and UTF-8 bytes for a `TEXT`.

For a value it can't encode, such as a `float` or an `int` over 64 bits, `encode_query` raises `TypeError` or `DataError`, before anything is sent.

`_run` sends the message with `sendall`, then reads the reply one message at a time. It reads 5 bytes for the type and length, then exactly that many bytes of body, calling `recv` until it has them. `'T'` gives the column names and types. Each `'D'` gives a row, decoded back into `None`, `int`, `str` or `bool`. `'C'` gives the number of rows changed. `'E'` gives an error, which `_run` holds while it reads on. `'Z'` ends the reply and says whether a transaction is open.

Once `_run` has read `'Z'`, it does one of two things:

- If it holds an error, it raises the PEP 249 exception for the error's SQLSTATE. The exception passes up through `cur.execute` to the caller.
- Otherwise it returns the columns, the rows and the count of rows changed to `cur.execute`, which keeps them on the cursor. For a query, `description` gets the columns and `rowcount` the number of rows returned. For a statement that returns no rows, `description` is `None` and `rowcount` is the number of rows changed. `fetchone` and `fetchall` then read the rows from memory, without touching the network.

So all of a query's rows have been read before `execute` returns.

If the socket drops or a reply can't be decoded, `_run` closes the connection and raises `OperationalError`. The next `execute` opens a new connection.

## Interface

| Object | What it offers |
|---|---|
| `connect(host, port)` | Opens a `Connection` |
| `Connection` | `cursor()`, `transaction()`, `close()` |
| `Cursor` | `execute(sql, params)`, `fetchone()`, `fetchall()`, `description`, `rowcount` |

- `execute` reads all of a query's rows before it returns.
- `rowcount` is the number of rows returned, or rows changed for a statement that returns none.

## Values

| TinySQL | Python |
|---|---|
| `NULL` | `None` |
| `INT` | `int` (64-bit) |
| `TEXT` | `str` (UTF-8) |
| `BOOL` | `bool` |

Any other Python type, or an `int` too big for 64 bits, raises an error before anything is sent.

## Transactions

- The connection is in autocommit mode: each statement outside a transaction commits on its own.
- `with conn.transaction():` groups statements, as in psycopg 3.
- Autocommit is the default because TinySQL runs one transaction at a time, so a forgotten commit would block every other client.

## Errors

The server's errors become PEP 249 exceptions, picked by the SQLSTATE code (the standard five-character error code), as psycopg does. Each carries the code as `sqlstate`.

| Exception | Such as |
|---|---|
| `DataError` | out of range, division by zero |
| `IntegrityError` | a broken `UNIQUE` or `NOT NULL` |
| `ProgrammingError` | syntax error, no such table |
| `NotSupportedError` | any code in class `0A` |
| `OperationalError` | lost connection, transaction rolled back after idling |
| `InternalError` | a bug in TinySQL, or a corrupted file |

## Connections

- Each service process opens one connection at start-up and keeps it; there's no pool yet.
- If the connection drops, the next `execute` opens a new one. The failed statement is never re-sent, as the server may already have run it.
- There's no client timeout; the server's idle timeout bounds waits.
