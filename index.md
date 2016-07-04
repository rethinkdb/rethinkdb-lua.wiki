# r #

r &rarr; r

The top-level ReQL namespace. Connections, cursors, errors, queries, and
driver instances have a property `r` that points to the driver instance
they were created with.

__Example:__ Set up your top-level namespace.

```lua
local r = require'rethinkdb'
```

## new ##

r.new([options]) &rarr; r

Creates an independent driver instance with the passed options.

- b64
- decode
- encode
- json_parser
- select
- socket
- unb64

## version/_VERSION ##

The loaded luarocks version string as a [semver](https://github.com/kikito/semver.lua).

## proto_V1_0 ##

Implementation of RethinkDB handshake version 1. Supports server version 2.3+. Passed to `proto_version` connection option.

## proto_V0_4 ##

Depreciated implementation of RethinkDB handshake version 0.4. Supports server version 2.0+. Passed to `proto_version` connection option. Will be removed in driver version 2.

## proto_V0_3 ##

Depreciated implementation of RethinkDB handshake version 0.3. Supports server version 1.16+. Passed to `proto_version` connection option. Will be removed in driver version 2.

## reql ##

r.reql._term_([args ...][, options]) &rarr; query

The terms accepted and their signatures are more dependent on the server
that the driver connects to.

__Example:__ Pseudo code showing term chaining forms.

```lua
r.reql.term(r.reql(), r.reql.term(), {option = true}).term().run()
```

### run ###

query.run(conn[, options][, function(err, cur) ... end)

Run a query on a connection, sending a cursor to the callback.

__Example:__ Run a query on the connection `conn` and print out every
row in the result.

```lua
r.table'marvel'.run(
  conn,
  function(err, cur)
    -- handle err
    cur.each(function(row)
      if row then print(row) end
    end, function(err)
      -- handle err
    end)
  end
)
```

## connect ##

r.connect([options, ][function(err, conn) ... end])

Create a new connection to the database server.  Accepts the following options.

- `host`: the host to connect to (default `localhost`).
- `port`: the port to connect on (default `28015`).
- `db`: the default database (default `test`).
- `auth_key`: the authentication key (default `''` empty string). __ _depreciated_ __
- `password`: replaces `auth_key` option.
- `proto_version`: the handshake implementation to use (default `r.proto_V1_0`).
- `ssl`: options passed to [luacrypto](https://luarocks.org/modules/luarocks/luacrypto) `ssl.wrap`
- `timeout`: max timeout for a network operation (default `20`).
- `user`: the user name for database (default `admin`).

If the connection cannot be established, a `ReQLDriverError` will be sent to the callback.

__Example:__ Opens a new connection to the database.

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

### close ###

conn.close([options])

Close an open connection.  Accepts the following options.

- `noreply_wait`. whether to wait for noreply writes to complete
  before closing (default `true`).  If this is set to `false`, some
  outstanding noreply writes may be aborted.

Closing a connection waits until all outstanding requests have
finished and then frees any open resources associated with the
connection.  If `noreply_wait` is set to `false`, all outstanding
requests are canceled immediately.

__Example:__ Close an open connection, waiting for noreply writes to finish.

```lua
conn.close()
```

__Example:__ Close an open connection immediately.

```lua
conn.close{noreply_wait = false}
```

### reconnect ###

conn.reconnect([options])


Close and reopen a connection.  Accepts the following options.

- `noreply_wait`. whether to wait for noreply writes to complete
  before closing (default `true`).  If this is set to `false`, some
  outstanding noreply writes may be aborted.

Closing a connection waits until all outstanding requests have
finished.  If `noreply_wait` is set to `false`, all outstanding
requests are canceled immediately.

__Example:__ Cancel outstanding requests/queries that are no longer needed.

```lua
conn.reconnect{noreply_wait = false}
```

### use ###

conn.use(db_name)

Change the default database on this connection.

__Example:__ Change the default database so that we don't need to
specify the database when referencing a table.

```lua
conn.use'marvel'
r.reql.table'heroes'.run(conn) -- same as r.reql.db'marvel'.table'heroes'.run(conn)
```

### noreply_wait ###

conn.noreply_wait()

`noreply_wait` ensures that previous queries with the `noreply` flag have been processed
by the server. Note that this guarantee only applies to queries run on the given connection.

__Example:__ We have previously run queries with the `noreply` argument set to `true`. Now
wait until the server has processed them.

```lua
conn.noreply_wait()
```

# cursor #

## next ##

## each ##

## to_array ##

## close (cursor) ##

cursor.close

Close a cursor. Closing a cursor cancels the corresponding query and frees the memory
associated with the open request.

__Example:__ Close a cursor.

```lua
cursor.close()
```

# errors #

error.ReQLError &rarr; error

```lua
```

## msg ##

error.msg &rarr; string

```lua
```

## message ##

error.message() &rarr; string

```lua
```
