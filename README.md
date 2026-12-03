# Terminal VPS Egg for Pterodactyl

A stable interactive terminal egg for Pterodactyl. The panel console attaches directly to an interactive shell inside the server container. `/home/container` persists as the server volume.

## What it does

- Starts `bash -i` or `sh -i` directly in the container
- Opens in `/home/container`; `HOME`, `PATH`, and `TERM` are set there
- Creates a persistent `.bashrc`, `projects/`, `downloads/`, `bin/`, and `.local/bin/`
- Shows a compact MOTD with OS, kernel, resources, and disk
- Optionally runs `/home/container/startup.sh` before opening the terminal
- Uses a one-line, yolks-safe startup command; Pterodactyl/Wings evaluates it reliably

## Import

1. Panel → **Admin** → **Nests** → select a nest → **Import Egg**.
2. Upload [`egg-terminal-vps.json`](egg-terminal-vps.json).
3. Create a server with this egg. Suggested minimum: 512 MB RAM, 1 GB disk, 100% CPU.
4. Start it. Use the Pterodactyl **Console** as the terminal.

No allocation is required unless software inside the container needs inbound ports.

## Startup variables

- `SHELL_BIN`: `bash` (default) or `sh`.
- `SHOW_MOTD`: `1` prints the boot status box; `0` hides it.
- `RUN_STARTUP_SCRIPT`: `1` runs `/home/container/startup.sh` if present; `0` skips it.

## Persistent layout

```text
/home/container/
├── .bashrc
├── .profile
├── startup.sh.example
├── projects/
├── downloads/
├── bin/
└── .local/bin/
```

Copy `startup.sh.example` to `startup.sh`, make it executable, then use `RUN_STARTUP_SCRIPT=1` to run it before the terminal opens. Keep long-running processes in it non-blocking, for example `nohup ./app > app.log 2>&1 &`.

## Console behavior

The console is a shell attached to the container. `exit` ends the shell, which stops the server. Start it again from the panel to reconnect.

The container is intentionally not a VM: only `/home/container` persists. System packages installed with `apt` exist until the container is recreated/reinstalled; scripts and project files should live under `/home/container`.

## Validate egg changes

```bash
python3 scripts/build_terminal_egg.py
python3 -m json.tool egg-terminal-vps.json >/dev/null
```

The builder enforces Pterodactyl/yolks constraints: startup has no newline, no unsafe `}}` sequence, and ANSI colors use real escape bytes.

## License

MIT. See [LICENSE](LICENSE).
