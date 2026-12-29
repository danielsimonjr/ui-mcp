# tools/

Repository scripts. One script; it stays at this path because `docs/SPEC.md` (10.1) and `todo.md`
reference it.

## probe-desktop.ps1

Answers the SPEC 10.1 question: can a stdio MCP server process create a real window?

The probe creates an actual WPF window, resolves its native `HWND`, and asks the OS
`IsWindowVisible`. A non-zero handle that the OS reports visible is the answer. A session id alone
is not proof, so the probe does not use one.

Run it twice — both runs are needed:

1. **Control** — from an ordinary interactive shell. It must report `createdWindow=True`.
2. **Test** — from inside the MCP server's process tree. That is the measurement.

The parent chain is recorded so the test run proves where it executed.

```powershell
pwsh -File tools/probe-desktop.ps1            # prints the result and writes JSON
pwsh -File tools/probe-desktop.ps1 -OutFile probe.json -HoldSeconds 6 -Title my-probe
```

Output: a console summary plus JSON at `%TEMP%\ui-mcp-desktop-probe.json` (change with
`-OutFile`). The window holds for `-HoldSeconds` (default 6) so an independent observer can see
it, then closes itself.

**When to re-run:** before any host move to an S4U scheduled-task trigger — see SPEC 10.1. The
production path (`ResumeStarship`, `InteractiveToken`) is retired; S4U is not tested.

**Encoding:** keep the file ASCII. A non-BOM em-dash has parse-bombed PowerShell on this machine.
