## [r](r/) ##

r &rarr; r

The top-level ReQL namespace.

__Example.__ Set up your top-level namespace.

```lua
local r = require'rethinkdb'
```

## [reql](reql/) ##

r._term_([args ...][, opts]) &rarr; query

The terms accepted and their signatures are more dependent on the server
connected the driver connects to.

__Example.__ Pseudo code showing term chaining forms.

```lua
r.term(r(), r.term(), {option = true}).term().run()
```

## [connect](connect/) ##

r.connect([opts, ][function(err, conn) ... end)

Create a new connection to the database server.  Accepts the following options.

- `host`: the host to connect to (default `localhost`).
- `port`: the port to connect on (default `28015`).
- `db`: the default database (default `test`).
- `auth_key`: the authentication key (default `''` empty string). __ _depreciated_ __
- `password`: replaces `auth_key` option.

If the connection cannot be established, a `ReQLDriverError` exception will be sent to the callback.

__Example.__ Opens a new connection to the database.

```lua
r.connect(
  {
    host = 'localhost',
    port = 28015,
    db = 'heroes',
    auth_key = 'hunter2'
  },
  function(err, conn)
    ...
  end
)
```

## [close](close/) ##

conn.close(opts={})


Close an open connection.  Accepts the following options.

- `noreply_wait`. whether to wait for noreply writes to complete
  before closing (default `true`).  If this is set to `false`, some
  outstanding noreply writes may be aborted.

Closing a connection waits until all outstanding requests have
finished and then frees any open resources associated with the
connection.  If `noreply_wait` is set to `false`, all outstanding
requests are canceled immediately.

__Example.__ Close an open connection, waiting for noreply writes to finish.

```lua
conn.close()
```

__Example.__ Close an open connection immediately.

```lua
conn.close({noreply_wait = false})
```

## [reconnect](reconnect/) ##

conn.reconnect([opts])


Close and reopen a connection.  Accepts the following options.

- `noreply_wait`. whether to wait for noreply writes to complete
  before closing (default `true`).  If this is set to `false`, some
  outstanding noreply writes may be aborted.

Closing a connection waits until all outstanding requests have
finished.  If `noreply_wait` is set to `false`, all outstanding
requests are canceled immediately.

__Example.__ Cancel outstanding requests/queries that are no longer needed.

```lua
conn.reconnect({noreply_wait = false})
```

## [use](use/) ##

conn.use(db_name)

Change the default database on this connection.

__Example.__ Change the default database so that we don't need to
specify the database when referencing a table.

```lua
conn.use('marvel')
r.table('heroes').run(conn) -- refers to r.db('marvel').table('heroes')
```

## [run](run/) ##

query.run(conn[, options][, function(err, cur) ... end)

Run a query on a connection, sending a cursor to the callback.

__Example.__ Run a query on the connection `conn` and print out every
row in the result.

```lua
r.table('marvel').run(
  conn,
  function(err, cur)
    cur.each(function(err, row)
      if row then print(row) end
    end)
  end
)
```

## [noreply_wait](noreply_wait/) ##

conn.noreply_wait()

`noreply_wait` ensures that previous queries with the `noreply` flag have been processed
by the server. Note that this guarantee only applies to queries run on the given connection.

__Example.__ We have previously run queries with the `noreply` argument set to `true`. Now
wait until the server has processed them.

```lua
conn.noreply_wait()
```

## [close (cursor)](close-cursor/) ##

cursor.close


Close a cursor. Closing a cursor cancels the corresponding query and frees the memory
associated with the open request.

__Example.__ Close a cursor.

```lua
cursor.close()
```

## [errors](errors/) ##

error.ReQLError &rarr; error

```lua
```

## [msg](msg/) ##

error.msg &rarr; string

```lua
```

## [message](message/) ##

error.message() &rarr; string

```lua
```
