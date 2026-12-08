# lucy deinit

*Stop managing a server and remove lucy's files*

`lucy deinit` removes lucy from the current server directory: `lucy.yaml`, `lucy-lock.yaml`, and `.lucy/`. The server itself stays, including its software, mods, plugins, worlds, and configuration, so it keeps running without lucy.

It also removes the server from your user's [known-server list](lucy-install#known-servers), so `lucy --server` no longer selects it. A failure to remove the entry is a warning.

> [!WARNING]
> `.lucy/` holds the only local backups and revision history for tracked files. `lucy deinit` deletes them permanently.

```bash
lucy deinit
```

Run it from the server directory. The command fails when there is nothing to remove.

## What remains

- Files lucy installed stay on disk and become unmanaged.
- Files that installations replaced move from `.lucy/displaced/` to `lucy-displaced/` in the server directory. Delete them when you no longer need them.
- Your global configuration, Java, all worlds, the network cache, and the global artifact store are untouched.

`lucy deinit` does not stop a running server or uninstall Java. Use [`lucy cache clear`](lucy-install#artifact-store-and-download-cache) to empty the shared network cache separately. Deinitialization removes the server's registry entry, so `lucy store gc` may reclaim the artifacts only that lock referenced.

`--json` prints the removed paths and any warning about the known-server entry. It accepts the [Global Flags](Global-flags).

See also [known servers](lucy-install#known-servers), [`lucy init`](lucy-init), and [`lucy install`](lucy-install).
