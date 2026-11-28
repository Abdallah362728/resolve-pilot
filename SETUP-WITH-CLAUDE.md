# Set up ResolvePilot on this computer

**For the person:** give this file to Claude Code (drag it into the chat, or paste its contents) and say
*"Follow this file and set everything up for me."* Claude will ask before it installs or removes anything.
Windows will show a few "Do you want to allow this app to make changes?" prompts; click **Yes**.

Everything below is written for Claude.

---

## What you are setting up, and for whom

ResolvePilot is a Claude Code plugin that lets you (Claude) edit, grade and render video in DaVinci Resolve.
The person in front of you was sent this file by a friend. Assume they are not a programmer: do the work
yourself, say in one plain sentence what you are doing at each step, and only hand them a step when it truly
needs their hands (a browser download, a Windows admin prompt, opening a project in Resolve).

This guide is written for **Windows 10/11**. On macOS or Linux, follow
https://github.com/Abdallah362728/resolve-pilot/blob/main/INSTALL.md instead and apply the same version rule
from step 3.

The setup is done when `resolve_status` returns `connected: true`. Work through the steps in order, but check
first and skip anything that is already in place. Every computer is different, so look before you act.

## Ground rules

- **Ask before anything that removes or replaces software**, and before closing Resolve if it is open (they may
  have unsaved work). Installing uv and the plugin needs no extra question; they asked for that by giving you
  this file.
- **Never send the person's name, email or other details to any website.** If a download needs a form, they
  do it in their own browser.
- **Do not take full-screen screenshots.** Other windows may show private things. If you need to see Resolve,
  capture only Resolve's own window.
- If a step fails, read the actual error and fix the cause. Do not retry the same thing in a loop.
- At the end, report what you did, what you skipped, and anything that still needs them.

## Step 1: Look at the machine

Collect these facts before changing anything:

- Windows version, and whether the current user can approve admin prompts.
- `uv --version` and `git --version` (is each one on PATH?).
- Whether the `claude` command exists on PATH (`claude --version`). The desktop app does not always add it.
- Whether DaVinci Resolve is installed, where, and which version:
  ```powershell
  Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\* |
    Where-Object { $_.DisplayName -like 'DaVinci Resolve*' } |
    Select-Object DisplayName, DisplayVersion, InstallLocation, UninstallString
  ```
  The default location is `C:\Program Files\Blackmagic Design\DaVinci Resolve\Resolve.exe`. Read the real
  version from the file: `(Get-Item '<path>\Resolve.exe').VersionInfo.ProductVersion`.
- Whether Resolve is running right now (`Get-Process Resolve`).
- Whether the plugin is already installed (`claude plugin list`, if the CLI exists).

Tell the person in two or three lines what you found and what you are going to do.

## Step 2: uv and git

- **uv** runs the plugin's small server, and downloads its own Python, so Python does not need to be installed.
  If it is missing:
  ```powershell
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
  ```
  It installs to `%USERPROFILE%\.local\bin`. Your current shell will not see it until restarted, so verify
  with the full path. Claude Code itself must be restarted later so the plugin can find `uv` (step 5).
- **git** is needed to fetch the plugin from GitHub. If it is missing, install it with
  `winget install --id Git.Git -e` when winget exists; otherwise ask the person to install it from
  https://git-scm.com/download/win.
- If a company laptop blocks these installs (policy, no admin rights), stop and tell the person exactly what
  was blocked. Do not look for ways around a block.

## Step 3: DaVinci Resolve, the right version

This is the step that most often goes wrong, so here is the reason behind the rule. On the free edition the
plugin talks to Resolve through a small script started in Resolve's Console. **Resolve 21.2 removed that
ability** (the Console no longer has `dofile` or `ffi`), so on 21.2 and newer the free edition cannot be
connected at all. Version **21.1.1** is the last one tested and known to work. Version 21.1.2 is untested, so
treat it like 21.2.

Decide by what you found:

| Situation | What to do |
|---|---|
| Resolve 18.5 up to 21.1.1 is installed | Keep it. Go to step 4. |
| No Resolve installed | Install 21.1.1 (below). |
| 21.1.2, 21.2 or newer, and they have paid **Studio** | Keep it. They enable *Preferences → System → General → External scripting using: Local* in Resolve, and no bridge is needed. Ask them whether they own Studio; do not guess. |
| 21.1.2, 21.2 or newer, free edition | Explain the reason above in plain words and ask whether you may replace it with 21.1.1. If yes, do the downgrade below. If no, stop here: the plugin cannot work on their version. |
| Older than 18.5 | Ask whether you may install 21.1.1 over it; back up first as below. |

### Getting the 21.1.1 installer

Blackmagic only hands out installers through a web form, so the person downloads it:

1. Ask them to open
   https://www.blackmagicdesign.com/support/download/1da0b14a2d19465ba8e214222b383b8f/Windows
2. They click **Download only** (bottom left of the form; nothing to fill in) and wait for
   `DaVinci_Resolve_21.1.1_Windows.zip` (about 3.7 GB) to finish.
3. They tell you when it is done. Look for it in their Downloads folder; if it is not there, ask where it went.

If that link no longer works, send them to https://www.blackmagicdesign.com/support, *Latest Downloads*,
"DaVinci Resolve 21.1.1 Update". Check that the disk has at least 15 GB free before you unzip.

Then:

1. Unzip into a new empty folder.
2. **Verify before running it.** `Get-AuthenticodeSignature` on the `.exe` must say `Valid` with the signer
   `Blackmagic Design Pty Ltd`, and its product version must be `21.1.1.x`. If either check fails, stop and
   tell the person; do not run it.
3. Install silently, elevated (the person clicks Yes on the admin prompt). It takes a few minutes:
   ```powershell
   Start-Process '<folder>\DaVinci_Resolve_21.1.1_Windows.exe' -ArgumentList '/i /q /noreboot' -Verb RunAs -Wait -PassThru
   ```
4. Confirm `Resolve.exe` now reports 21.1.1.x, then delete the unzipped folder (keep or delete the zip as
   they prefer).

### Downgrading from a newer version

Do these in order. The backup comes first because projects opened in a newer Resolve may not open in an
older one.

1. If Resolve is running, ask the person to save their work and close it. Wait until the process is gone.
2. Copy their whole Resolve data folder, which holds the projects and settings, to a dated backup and check
   that the file count and total size match:
   ```powershell
   robocopy "$env:APPDATA\Blackmagic Design\DaVinci Resolve" "$env:USERPROFILE\Documents\Resolve-backup-<date>" /E /R:1 /W:1
   ```
   A robocopy exit code below 8 means success. If they keep projects in a different library location or on a
   server (PostgreSQL / cloud library), tell them that part is not covered and let them decide.
3. Uninstall with the `UninstallString` you found in step 1, silent and elevated, for example
   `msiexec /x {GUID} /qn /norestart`. The GUID differs per version, so read it from the registry; do not
   reuse one from elsewhere. Leave "Blackmagic RAW" and "Control Panels" entries alone.
4. Confirm `Resolve.exe` is gone and the data folder is still there, then install 21.1.1 as above.
5. Tell them where the backup is, and that Resolve will keep offering updates: they should decline, and can
   switch the check off in *Preferences → System → General*.

### First launch

If Resolve has never been opened on this machine, ask the person to open it once and finish the welcome
screens. If it will not start (very old graphics card, missing drivers), report the message they see; that is
a Resolve problem the plugin cannot fix.

## Step 4: Install the plugin

If the `claude` command exists, run:

```
claude plugin marketplace add Abdallah362728/resolve-pilot
claude plugin install resolve-pilot@resolve-pilot --scope user
```

If it does not, ask the person to type these two lines into the Claude Code chat box, one at a time:

```
/plugin marketplace add Abdallah362728/resolve-pilot
/plugin install resolve-pilot@resolve-pilot
```

If the plugin was already installed, update it instead so they get the newest fixes:
`claude plugin marketplace update resolve-pilot` then `claude plugin update resolve-pilot@resolve-pilot`.

## Step 5: Restart Claude Code, then connect

The plugin's tools only appear in a new session, and a new session is also what picks up a freshly installed
`uv`. So tell the person, in these words or similar:

> Close Claude Code completely and open it again. Then open DaVinci Resolve, open any project (a new empty
> one is fine), and type `/resolve-pilot:setup`.

If you are still the one talking to them after the restart (they gave you this file again or said "continue"),
do the connection yourself:

1. Call `resolve_status`.
2. If `bridge_blocked` is true, the Resolve version is wrong: go back to step 3.
3. If Resolve is not running, call `resolve_launch` and ask them to open a project. The bridge needs the main
   window with a project open; the Project Manager screen is not enough.
4. Call `resolve_start_bridge`. It brings Resolve's Console to the front and types one line, so ask them not
   to touch the keyboard for a few seconds.
5. Call `resolve_status` again and confirm `connected: true`. Tell them the Resolve version and the open
   project, and give two or three examples of what they can now ask for.

## When something does not work

| What you see | Likely cause and fix |
|---|---|
| The `resolve` tools are missing after the restart | `uv` is not on the PATH Claude Code sees. Check `uv --version` in a fresh terminal. If uv is installed but not found, sign out of Windows and back in, or restart the computer, then reopen Claude Code. |
| `resolve_start_bridge` says the main window was not found | No project is open, or Resolve is still on the Project Manager. Ask them to open a project. |
| "could not bring Resolve to the foreground" or "focus changed before typing" | Another window grabbed focus. Ask them to click once on Resolve and leave the keyboard alone, then try again. |
| "the Console window did not open (F6 may be remapped)" | They open it by hand: in Resolve, menu *Workspace → Console*. Then call `resolve_start_bridge` again. |
| The Console shows `attempt to call global 'dofile'` | Resolve is 21.2 or newer on the free edition. Step 3. |
| The Console shows a "cannot open" file error | The bridge script path is wrong or unreadable. Call `resolve_install_bridge` and retry. If the Windows user name contains non-English letters, this is a possible cause that has not been tested; show them the path and report it. |
| The bridge says its port is busy | An old bridge is still running in this Resolve session, which is fine: `resolve_status` should already connect. Otherwise restart Resolve. |
| Auto-typing never works on this machine | Use the manual way: they press **F6** in Resolve, paste the `console_command` that `resolve_status` prints, and press Enter. Next time it is F6, Up arrow, Enter. |
| Antivirus or a firewall prompt appears | The bridge listens only on this computer (`127.0.0.1`), with a secret token per session. It is safe to allow; nothing is exposed to the network. |
| Resolve was restarted | The bridge runs once per Resolve session. Start it again with `/resolve-pilot:setup`. |

Transcription and image upscaling use separate open-source tools that are downloaded only when first needed.
The plugin asks before downloading them, so leave them out of this setup.

## Finish

Give the person a short summary:

- what was already there, what you installed or changed, and what you skipped;
- where the Resolve backup is, if you made one;
- the one thing to remember each time: open a project in Resolve, then type `/resolve-pilot:setup` (or just
  ask for an edit, and you will connect by yourself);
- the one thing to avoid: accepting a Resolve update on the free edition.
