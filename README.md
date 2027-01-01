# Windows Terminal Session Manager (`s`)

[![npm version](https://img.shields.io/npm/v/wtsm?logo=npm)](https://www.npmjs.com/package/wtsm)

Save multi-tab Windows Terminal layouts and startup commands, then relaunch them with a single command.

![Windows Terminal Session Manager demo](https://raw.githubusercontent.com/adityacodepublic/wtsm-cli/main/docs/demo.gif)

## Install

Requires Node.js 18+ and Windows Terminal (`wt`).

```bash
npm install -g wtsm
```

## Usage

### Create a session and add tabs

```bash
s create work

cd C:\Projects\api
s add work          # prompts for an optional startup command (e.g. npm run dev)

cd C:\Projects\web
s add               # no name -> pick an existing session interactively
```

You can also run `s <name> add` from any folder to append the current working directory.

### Browse or delete sessions

```bash
s ls
```

| Key | Action |
|---|---|
| `↑` / `↓` | Move between sessions |
| `→` | Inspect tabs inside the selected session |
| `Ctrl+D` | Delete the selected session or tab |
| `q` / `Esc` / `Ctrl+C` | Exit |

### Launch a session

```bash
s work              # open all saved tabs in a new Windows Terminal window
s work -c           # open in the current Windows Terminal window (--current)
```

## How it works

```text
s create / s add ──▶ ~/.wts-sessions.json   ({ name: [{ path, command }] })
                               │
s <name> [-c]                  ▼
             Build wt.exe args (-p "Windows PowerShell" -d <path> ...)
                               │
               ┌───────────────┴───────────────┐
               ▼ (-c inside WT_SESSION)        ▼ (default or fallback)
        wt -w 0 <tabs>                  detached wt <tabs>
        (current window)                  (new window)
```

- Session definitions are stored as plain JSON at `~/.wts-sessions.json`.
- When `-c` / `--current` is passed, `s` checks `process.env.WT_SESSION` before targeting `-w 0` and falls back to a detached new window if targeting the current window fails.
- Each tab with a startup command launches `powershell -NoExit -Command <cmd>` so the shell stays open after the command runs.

## Limitations

- Tabs currently launch with the `Windows PowerShell` profile only.
- Does not auto-detect the active shell profile or capture already-open terminal panes.

## License

[MIT](LICENSE.md)