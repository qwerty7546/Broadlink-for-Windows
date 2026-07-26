# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Broadlink for Windows (`WinBroadlink`) is a Delphi/VCL desktop GUI application (Win32) for
controlling Broadlink WiFi/IR/RF devices (universal remotes, WiFi switches/bulbs). It manages
devices, buttons, macros, timers, and locations, storing everything in a local SQLite database.
Actual device communication (send/learn/discover) is delegated to the
[python-broadlink](https://github.com/mjg59/python-broadlink) library via two vendored Python
scripts shipped alongside the app. A second executable, `SendBLCommand.exe`, is a small CLI that
talks to the running GUI over Windows IPC so external tools/scripts can trigger commands.

## Repository layout

- `WinBroadlink.dpr` / `WinBroadlink.dproj` — main GUI application project (VCL, Win32).
- `SendBLCommand.dpr` / `SendBLCommand.dproj` — companion command-line utility project.
- `PGBroadlink.groupproj` — Delphi project group that builds both of the above together.
- `UF*.pas` / `UF*.dfm` — VCL forms (one unit pair per dialog/window), e.g.:
  - `UFBroadlink` — main window (device/button grid, menu actions, IPC message handler, process execution).
  - `UFAddDevice`, `UFAddButton`, `UFAddLightButton`, `UFAddMacroButton` — "add" wizards for devices/buttons.
  - `UFMacros`, `UFNewMacro` — macro management.
  - `UFTimers`, `UFrTimer` (a `TFrame`), `UFAddTimer` — scheduling UI and the timer-firing engine.
  - `UFLocations`, `UFNewLocation` — named locations used for sunrise/sunset-relative timers.
  - `UFBLDev`, `UFSetUpBl`, `UFShareInfo`, `UFInstructions` — device naming, WiFi setup, shared-DB info, first-run instructions.
- `UDMBroadlink.pas`/`.dfm` — the `TDMBroadlink` data module: owns all `TFDConnection`/`TFDQuery`/`TFDTable` (FireDAC/SQLite, local DB) and `TUniConnection`/`TUniQuery`/`TUniTable` (UniDAC/MySQL, shared remote DB) components. This is the single source of truth for every SQL query in the app — there is no separate data/repository layer.
- `broadlink_cli2`, `broadlink_discovery2` — vendored Python 3 scripts (not a package) that wrap `python-broadlink` to send/learn IR-RF codes and discover devices on the LAN.
- `waitfile` — sentinel file used during the RF "scan + learn" two-step flow (see below); normally empty/absent.
- `Database Specs` — connection info and DDL for the shared MySQL device-code database (`Manufacturer`, `Device`, `Buttons` tables). Treat this file's contents as sensitive; do not copy the credentials elsewhere.
- `Install/setup.exe` — prebuilt installer artifact (not something to regenerate from source in this repo).
- `*.res`, `*.ico`, `*.bmp`, `*.png`, `*.identcache`, `*.dsk` — build/resource artifacts and IDE desktop-state files; not source of truth for behavior.

## Build

This is a Delphi/RAD Studio (Embarcadero) project — there is no cross-platform build here and no
package.json/Makefile. Building requires RAD Studio/Delphi installed on Windows (the `.dproj` files
reference `$(BDS)` — the Borland/RAD Studio install dir).

- Build both executables: open `PGBroadlink.groupproj` in the IDE, or from an RAD Studio command
  prompt: `msbuild PGBroadlink.groupproj /t:Build`.
- Build a single project: `msbuild WinBroadlink.dproj` or `msbuild SendBLCommand.dproj`.
- Target platform is Win32 only (`TargetedPlatforms=1`), Config is `Debug` or `Release`.
- There is no automated test suite, linter, or CI config in this repo — verification is manual,
  by running the built `WinBroadlink.exe` against real or emulated Broadlink hardware.

## Runtime dependencies (not part of the Delphi build)

The GUI app shells out to system `python` at runtime, so a working Python 3 install matters as
much as the Delphi build when testing changes:

- Python 3 on PATH, with `pip3 install broadlink pypiwin32` (per `README.md`).
- `broadlink_cli2` and `broadlink_discovery2` must sit next to `WinBroadlink.exe` at runtime — the
  app invokes them via a relative `cd "<AppDir>"` in a generated batch file, not an absolute path.

## Architecture notes

**Command execution is batch-file + external process, not in-process.** Every action that talks to
a physical device (send code, discover, learn) works the same way: `TFBroadlink` builds a
`TStringList` of shell commands (`cd` into the app dir, then a `python broadlink_cli2 ...` or
`python broadlink_discovery2 ...` invocation with device args interpolated as strings), saves it to
`Commands.bat` in the app directory, and runs it with JCL's async `Execute(file, callback)`
(`JclSysUtils`). Output streams back line-by-line into `TFBroadlink.ExecOut`, which branches on a
`CurrOperation` flag (e.g. `'Discovery'`) to know how to parse the text (e.g. `Manufacturer : ...
DeviceModel : ... DevType : ... Host : ... Mac : ...` lines from `broadlink_discovery2`). When
touching command-sending code, keep the string-building and the `ExecOut` parser for that operation
in sync — they are two halves of one contract with no shared schema.

**Two-process IPC via `WM_COPYDATA`.** `SendBLCommand.exe` is a separate console EXE that requires
`WinBroadlink.exe` to already be running. It looks up the main form by window class/caption
(`FindWindow('TFBroadlink', 'Broadlink for Windows')`), writes its arguments to
`<AppDir>\SendCommand.txt`, then sends a `WM_COPYDATA` message containing just a command name
(`'SendCommand'`, `'SendMacro'`, or `'SendBLCommand'`). `TFBroadlink.OnCDMessage` (declared as the
`WM_COPYDATA` message handler) reads that command name, re-reads `SendCommand.txt` for the actual
arguments, looks up the device/button/macro in the DB, and then runs the same
build-batch-file-and-`Execute` flow described above. When changing this protocol, both sides
(`SendBLCommand.dpr` and `UFBroadlink.pas`'s `OnCDMessage`) must be updated together, and the
window class name `TFBroadlink` / caption `Broadlink for Windows` in `SendBLCommand.dpr` must match
the main form.

**Two databases, two data-access stacks, one data module.** `TDMBroadlink` (`UDMBroadlink.pas`) is
a single non-visual data module holding:
- FireDAC (`TFDConnection` "FDCBL" + `TFDQuery`/`TFDTable` components prefixed `Q`/`T`) against a
  local SQLite file, default `<AppDir>\Broadlink.db` (overridable via `Broadlink.ini`
  `[Settings] DBFile=`). This holds the user's own devices, buttons, macros, timers, locations.
- UniDAC (`TUniConnection` "UCCommonDB" + `TUniQuery`/`TUniTable` components prefixed `QCommon`/`TCommon`)
  against the shared MySQL "common" device-code database described in `Database Specs`, used to
  look up/share known remote codes by manufacturer/model rather than re-teaching them. It has
  `LocalFailover` enabled and auto-reconnects (`RetryMode := rmReconnectExecute`) on connection loss.
  Any new lookup against the shared code database should go through this connection, not FireDAC.

There is no ORM/repository abstraction — forms call named `TFDQuery`/`TUniQuery` components on
`DMBroadlink` directly (e.g. `DMBroadlink.QGetBLDevByName.ParamByName(...)`). New queries are added
as new components on the data module (in the Delphi Form/DataModule designer, reflected in
`UDMBroadlink.dfm`), not as ad-hoc SQL strings scattered in the forms.

**Timers engine.** `UFTimers` (`TFTimers`) runs a `TTimer` (`TCheckTimers`) that periodically polls
`QGetDueTimers` for due rows and fires the associated device command or macro, then either deletes
a one-shot timer or reschedules a repeating one (interval-based, or daily relative to
sunrise/sunset at a saved `TLocations` entry, computed via `GpTimezone`). Timer logic and firing
share the same "build batch file → `Execute` → parse in `ExecOut`" path used everywhere else.

**RF learning is a two-phase flow gated by a file.** For RF (as opposed to IR) learning,
`broadlink_cli2 --rfscanlearn` first sweeps for the RF frequency, then prints an instruction and
polls for the presence of a file named `waitfile` in the working directory before proceeding to
capture the actual RF code. The Delphi side is expected to create/remove this file at the right
point in its UI flow to unblock the Python script; don't remove this handshake without updating
both sides.

## Conventions to follow when editing this codebase

- Follow existing Delphi naming: form classes `TF<Name>` in unit `UF<Name>.pas`/`.dfm`; frames
  `TFr<Name>`; the data module `TDMBroadlink` in `UDMBroadlink.pas`/`.dfm`. Keep the `.pas`/`.dfm`
  pair in sync — never edit the generated `{$R *.dfm}` section by hand; use the Delphi form
  designer for visual/component changes and hand-edit only the Pascal logic.
- Device-command strings sent to `broadlink_cli2`/`broadlink_discovery2` are built with simple
  string concatenation and interpolated directly into a batch file executed by the shell; keep new
  device/button/macro name handling consistent with the existing quoting used in these call sites
  (they are already a command-injection-shaped pattern, so avoid making it worse — e.g. don't
  concatenate additional unsanitized user input into these lines without at least matching the
  existing quoting approach).
- `Database Specs` contains live shared-database credentials — do not weaken this into a
  more-widely-read location, and do not print/log its contents.
