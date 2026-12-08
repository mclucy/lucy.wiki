# lucy status

*Display an overview of the current server*

Show the server and installed packages in the current workspace. When `lucy.yaml` declares a server name, it appears in the overview.

```bash
lucy status
lucy status --long
lucy status --from-lock
```

## Flags

**`--from-lock`** (boolean, default: `false`)

Read `lucy-lock.yaml` instead of inspecting installed files.

**`--logo`** (string, default: `small`)

Choose `small`, `large`, or `none`.

**`--long, -l`** (boolean, default: `false`)

Show every package in a name, version, and path table.

See [Global Flags](Global-flags) for JSON and output options.
