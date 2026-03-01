# pgtmp

Per-directory ephemeral PostgreSQL databases using your system's existing Postgres installation. No Docker, no containers — just `initdb` in the current directory.

Designed for local development, test suites, and data processing pipelines where you need a real Postgres instance but don't care about durability.

## Install

### System-wide

```bash
curl -fsSL https://raw.githubusercontent.com/xvaara/pgtmp/main/pgtmp -o /usr/local/bin/pgtmp
chmod +x /usr/local/bin/pgtmp
```

### User-local (`~/.local/bin`)

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/xvaara/pgtmp/main/pgtmp -o ~/.local/bin/pgtmp
chmod +x ~/.local/bin/pgtmp
```

Make sure `~/.local/bin` is on your `PATH`. Add this to your `~/.bashrc` or `~/.zshrc` if it isn't:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### Clone and symlink

```bash
git clone https://github.com/xvaara/pgtmp.git
ln -s "$(pwd)/pgtmp/pgtmp" /usr/local/bin/pgtmp
# or for user-local:
# ln -s "$(pwd)/pgtmp/pgtmp" ~/.local/bin/pgtmp
```

### Requirements

- Bash 4+
- PostgreSQL (system install — needs `initdb`, `pg_ctl`, `psql` on `PATH`)
- `lsof` (for port conflict detection)

## Quick start

```bash
cd my-project
pgtmp
```

That's it. On first run, `pgtmp` will interactively set up a database in `./var/` and drop you into `psql`. When you exit, the server stops automatically.

### Setup prompts

```
Role name [youruser]:
Bind to localhost:5432? [y/N]:
Extensions to install [timescaledb]:
Optimize for ephemeral dev/test (disable fsync, etc.)? [Y/n]:
Run a tune command? [Y/n]:
```

All choices are saved to `./var/config` and reused on subsequent runs.

## Commands

| Command | Description |
|---|---|
| `pgtmp` | Setup (if needed) + connect. Stops server on exit. |
| `pgtmp setup` | Interactive setup only, no connect. |
| `pgtmp start` | Start the server in the background. |
| `pgtmp stop` | Stop the server. |
| `pgtmp restart` | Restart the server. |
| `pgtmp status` | Check if the server is running. |
| `pgtmp connect` | Connect via `psql`, starting the server if needed. |
| `pgtmp url` | Print the connection URL. |
| `pgtmp logs` | Tail the server log. |
| `pgtmp reset` | Wipe the database and re-initialize from saved config. |
| `pgtmp rm` | Remove everything (`./var/` and socket symlink). |

### Options

```
-d, --directory /path/to/data    Data directory (default: ./var)
```

## How it works

1. **`initdb`** creates a cluster in `./var/db/`
2. The unix socket lives in `./var/` and is **symlinked to `/tmp/`** so bare `psql` works
3. Config is tuned for the options you chose (extensions, port, speed, etc.)
4. On `connect` (or bare `pgtmp`), the server starts, you get a `psql` session, and the server stops when you exit

### Socket symlink

Postgres clients default to looking for sockets in `/tmp`. Instead of configuring the socket directory globally, `pgtmp` symlinks the per-directory socket to `/tmp/.s.PGSQL.<port>`. Stale symlinks from crashed instances are detected and cleaned up automatically.

### Port conflict detection

Before starting, `pgtmp` checks if the port is already in use (TCP and unix socket). If there's a conflict, it prompts you to pick a different port and updates the config accordingly.

### Ephemeral speed optimizations

When enabled (the default), these settings trade durability for speed:

| Setting | Value | Effect |
|---|---|---|
| `fsync` | off | Skip kernel flush-to-disk |
| `full_page_writes` | off | No crash recovery page images |
| `synchronous_commit` | off | Don't wait for WAL flush |
| `wal_level` | minimal | Least WAL overhead |
| `max_wal_senders` | 0 | Required for minimal WAL |
| `wal_buffers` | 64MB | Batch WAL writes |
| `min_wal_size` | 80MB | Fewer checkpoint cycles |
| `max_wal_size` | 2GB | Fewer checkpoint cycles |
| `random_page_cost` | 1.1 | Assume SSD |
| `effective_io_concurrency` | 200 | SSD-appropriate parallel I/O |
| `checkpoint_completion_target` | 0.9 | Spread checkpoint I/O |

These are applied **after** any tune command runs, so they always take precedence.

## Per-directory isolation

Each project gets its own database in its own `./var/` directory. You can run multiple instances simultaneously on different ports:

```bash
# Terminal 1
cd ~/project-a
pgtmp start

# Terminal 2
cd ~/project-b
pgtmp start   # will detect port conflict and offer a different port
```

## Examples

### Use with a test suite

```bash
cd my-app
pgtmp setup          # one-time setup
pgtmp start          # start before tests
DATABASE_URL=$(pgtmp url) npm test
pgtmp stop
```

### Quick throwaway database

```bash
mkdir /tmp/scratch && cd /tmp/scratch
pgtmp                # setup + connect
# ... experiment ...
# exit psql, server stops
pgtmp rm             # clean up
```

### Reset between test runs

```bash
pgtmp reset          # wipes data, re-creates from saved config
```

## License

MIT

## Credits

Originally based on [pglite](https://github.com/solidsnack/pglite) by solidsnack.
