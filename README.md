# i3vm4windows

A tiling window manager for Windows, inspired by [i3wm](https://i3wm.org/).
Written in C# / .NET 10 with a WPF host process and Win32 interop.

## Design

The project is split in two layers:

| Project | Purpose |
|---|---|
| `src/i3vm4windows.Core` | Pure layout engine: an i3-style container tree (workspace -> split containers -> window leaves), focus/move/orientation operations, and rectangle computation. No Windows dependencies; fully unit tested. |
| `src/i3vm4windows.Config` | i3 configuration parser: comments, line continuations, `set` variables and `bindsym` lines mapped to the app's tiling actions. No Windows dependencies; fully unit tested. |
| `src/i3vm4windows.App` | WPF host process. Discovers top-level windows via `EnumWindows`, tracks show/hide/destroy through `SetWinEventHook`, applies the computed layout with `SetWindowPos`, and registers global hotkeys via `RegisterHotKey` on a message-only window. Runs from the system tray. |
| `tests/i3vm4windows.Core.Tests` | xUnit tests for the layout engine. |
| `tests/i3vm4windows.Config.Tests` | xUnit tests for the configuration parser. |

## Configuration

Key bindings are configured with a regular i3 configuration file:

- Location: `%USERPROFILE%\.config\i3\config` (the Windows counterpart of
  `~/.config/i3/config`), or the path given as the first command-line
  argument.
- When the file is missing or yields no usable bindings, the built-in
  default configuration below applies.
- Supported: comments, blank lines, backslash line continuations,
  `set $name value` variables (quoted or not),
  `bindsym <keys> <command>` directives and the `min_window_width <px>`
  layout directive. Later bindings for the same key
  combination replace earlier ones, like i3 does.

The parser is built from statements: every directive (`bindsym`, `exec`,
`set`, the bar block's, and the commands a bindsym nests — `workspace`,
`layout`, `exec "program"`, ...) is an `IConfigStatement` resolved from
an IoC container by name and executed with its parameters; unknown
statements warn. A statement of your own is a class implementing
`IConfigStatement` registered in the `IServiceCollection` passed to
`I3ConfigParser.Parse`. Command statements also own their runtime
behavior: parsing captures it as a `Run` delegate in the binding, and
when the hotkey fires the app hands it an `IConfigRuntime` — the window
manager, the binding modes and the process launcher behind one
interface.
- Bindings must include the Win key (`Mod4`): the app owns the Win key and
  dispatches combinations through its keyboard hook.

| Command | Action |
|---|---|
| `workspace <n>` / `workspace <n>: name` | Switch to workspace n |
| `workspace back_and_forth` | Switch to the workspace that was active before the current one on this display |
| `move container to workspace <n>` | Move focused window to workspace n |
| `focus left` / `focus right` | Focus previous / next window |
| `move left` / `move right` | Move focused window within its split |
| `split toggle`, `layout toggle split` | Toggle split orientation |
| `layout tabbed` | Present the focused window's split as tabs: one window shows at a time, focus left / right switches between them |
| `layout default` | Return the split to normal tiling |
| `kill` | Close focused window |
| `reload` | Restart the app, reloading the configuration — same as the tray menu's "Reload configuration": `exec` autostarts do not run again, `exec_always` do |
| `move workspace to output next` | Move the active workspace to the next monitor |
| `exec [--no-startup-id] <program> [args]` | Start a program, e.g. a rofi-style launcher: `bindsym $mod+Space exec "C:\path\launcher.exe"` — a quoted path keeps its spaces |
| `exec [--no-startup-id] <program> [args]` as its own directive | i3's autostart: start the program when the app starts with this configuration |
| `mode "<name>"` | Enter a binding mode (or return to the default one with `mode "default"`) |
| `resize grow\|shrink width\|height <px> ...` | Resize the focused window along the split axis; the sibling windows adapt |

Binding modes, like i3's: `mode "name" { ... }` collects its own bindsym
lines — they may omit the Win key — and `mode "name"` enters the mode.
While a mode is active, only its bindings work and unmatched keys still
reach the focused window. The classic resize mode:

```i3
mode "resize" {
  bindsym Left resize shrink width 10 px or 10 ppt
  bindsym Right resize grow width 10 px or 10 ppt
  bindsym Up resize shrink height 10 px or 10 ppt
  bindsym Down resize grow height 10 px or 10 ppt
  bindsym Return mode "default"
  bindsym Escape mode "default"
}
bindsym $mod+r mode "resize"
```

Exec paths expand Windows environment variables (`%USERPROFILE%`) and a
leading `~` to the user profile, so `%USERPROFILE%\copyq\copyq.exe` and
`~\copyq\copyq.exe` both work.

Workspace names must be numeric (plain `3` or `3: web`). Everything the app
cannot perform — non-numeric workspace names, `bindsym --release`,
`bindcode` — is ignored with a warning written to the debug output; other
i3 directives (`font`, `bar`, `gaps`, ...) are ignored
silently.

Window rules: `for_window [class="..." title="..."] floating enable` leaves
matching windows entirely alone — they are never tiled, hidden or moved
(the app has no floating layout). Class and title are case-insensitive
regular expressions, like i3's criteria. Example — Vivaldi's profile
picker, which Chromium-styled windows would otherwise have tiled:

```i3
for_window [class="Chrome_WidgetWin_1" title="^Vivaldi$"] floating enable
```

A move rule sends matching windows to a fixed workspace when they appear,
hidden until that workspace is shown — e.g. every Vivaldi window joins
workspace 3:

```i3
for_window [title="Vivaldi$"] move container to workspace 3
```

A scratchpad rule sends matching windows into the scratchpad the moment
they appear — hidden until a `scratchpad show` binding reveals them:

```i3
for_window [title="^Möteskomprimeringsvy"] move scratchpad
```

Rules apply when a window appears (or after `Win+Y` rescan); windows that
are already managed keep their workspace until moved by hand.

The focused window toggles between tiling and floating with
`floating toggle` (default `Win+Shift+Space`): a tiled window is released
to move and resize freely — visibly inset from the tile it leaves, always
on top (`WS_EX_TOPMOST`) so it does not sink behind the tiling when it
loses the focus, and staying floating across rescans and workspace
switches — and a floating window joins the tiling of the display it is
on, even when a `for_window` floating rule excluded it: the explicit
toggle wins.

`exec_always "program"` works like `exec` (autostart at the top level,
launch command in a binding), but it also runs when the configuration is
reloaded: the tray menu's "Reload configuration" restarts the app with
`--ignore-exec`, so plain `exec` runs only on a real start (or on demand
from a binding), while `exec_always` runs on every start and reload.
Only one instance runs at a time (a global mutex); a second start exits
immediately, and the old instance exits for real on reload (WebView2's
browser process would otherwise keep it alive with its tray icon).

Quake-style toggling (a terminal that shows and hides from any
workspace) binds `[class="..." title="..."] scratchpad show`: a hidden
window shows on the workspace that is active, one visible on another
workspace follows the user instead of hiding, and one already on the
active workspace hides and takes focus back — the window's own
visibility is the state, so the toggle survives restarts:

```i3
bindsym $mod+Tab [class="CASCADIA_HOSTING_WINDOW_CLASS"] scratchpad show
```

Tabs: `layout tabbed` (default `Win+W`) presents the windows of the
focused window's split as tabs — the focused window covers the whole
area and the others hide. Focus left / right (`Win+Left` / `Win+Right`)
switches between them, `layout default` (`Win+E`) returns the split to
normal tiling. A window restored from the taskbar becomes the active tab.

New windows join the workspace that is active on the display you are
working on, even when the program opens its window on another display.

Windows that refuse to shrink below a program-imposed minimum size (most
Chromium-based programs insist on about 500 pixels) keep that size; the
sibling windows share the remaining space, so nothing overlaps.

Minimum window width: `min_window_width <px>` (default `400`) sets the
smallest width a horizontal split gives its children. When a split can no
longer fit that width for every child, the windows stop shrinking and
overlap like a spread deck of cards instead — each window keeps the minimum
width and shows a strip of itself to the left of the next one, the focused
window staying on top. Stacked (vertical) splits are unaffected.

Default workspace layout: `workspace_layout tabbed|default` (default
`default`) makes every new workspace start as tabs, like the
`layout tabbed` command applied from the start.

Focus follows mouse: `focus_follows_mouse yes|no` (default `no`) — when
`yes`, moving the pointer onto a managed window of the active workspace
focuses it, and closing a window returns focus to the previously focused
one rather than the first.

## Default key bindings (v0.4)

Workspaces are global and each is bound to the display it was created on;
new workspaces are created on the display that has focus. Each display shows
the workspace that is active on it. A window never changes workspace on its
own: it keeps its workspace through display (re)configurations, a Win-drag
drops it into the workspace that is active where it lands, and new windows
open in the workspace the user is on — or the one a `for_window` rule names,
wherever on screen they appear.
The bindings below are the built-in default configuration; a user
configuration file replaces them.

| Keys | Action |
|---|---|
| Win + 1 .. Win + 9 | Switch to workspace 1-9 on the display it is bound to; focus and mouse pointer follow there, and no other display changes |
| Win + Shift + 1 .. 9 | Move focused window to workspace 1-9 (visible when that workspace is active on its display) |
| Win + Left / Right | Focus previous / next window |
| Win + Shift + Left / Right | Move focused window within its split |
| Win + Enter | Toggle horizontal / vertical split orientation |
| Win + W | Present the split as tabs |
| Win + E | Return the split to normal tiling |
| Win + Q | Close focused window |
| Win + X | Move the active workspace to the next monitor; the mouse pointer follows it there |
| Win + Y | Rescan windows and re-apply layout |
| Win + Left drag | Move the window under the pointer; a tiled window floats for the drag's duration and tiles back in where it lands (same display: its workspace; another display: the one active there) |
| Win + Right drag | Resize the window by the corner nearest the click |

While the app runs, it owns the Win key completely: the Start menu never
opens on a Win press, and every key pressed while Win is held either
triggers one of the app's actions or is consumed — shell shortcuts such as
Win+L, Win+D, Win+E and Win+number taskbar activation are disabled
(Ctrl+Esc still opens the Start menu). This also means no other program
can see the Win key, so mouse utilities like AltSnap must use another
modifier (its default Alt works fine).

Managed windows are locked to their tiled position: moving a window (or
maximizing it) snaps back to its rectangle, and resizing is only allowed
along the split axis — the width in horizontal splits, the height in vertical
splits. A permitted resize is kept and the sibling windows in the split adapt
proportionally; everything else reverts. Use Win+Shift+Left/Right to move
windows within the tiling instead.

Notifications and transient surfaces are never tiled: dialog boxes,
message boxes and every other owned window (they stay above their owner,
like i3 floats the dialog window type), tool windows, no-activate
windows (toasts, tray pop-ups), menus, tooltips and pop-ups without a
caption.

## Display changes

The app reacts to display configuration changes (a monitor being connected,
disconnected or reconfigured) immediately and re-tiles after a short debounce:

- workspaces bound to a disconnected display move to the primary display;
  the workspace that was active on it becomes active there, so its windows
  stay visible and reachable;
- a reconnecting display starts on a fresh workspace;
- work areas are refreshed on resolution changes, so layouts follow the new
  geometry.

## Logging

The app writes a plain-text log to `%LOCALAPPDATA%\i3vm4windows\log.txt`:
configuration loading (with every parse warning), hotkey dispatches, the
win_key passthrough decision on every Win press, display changes and
refresh failures — each line time-stamped. The tray menu's "Open log"
opens it in your default text editor.

## Bar

Every display carries a bar, like i3's status bar: the workspace numbers
bound to the display with the active one highlighted, and — when the
workspace shows tabs — every tab's window title with the active one
highlighted, hidden tabs included. The tiler takes the bar's strip off
the work area, and the bar floats above everything else; maximized
floating windows can slide under it.

The `bar { ... }` block configures it:

```i3
bar {
  position top          # or bottom
  height 30
  font "Segoe UI, Segoe UI Emoji" 13   # the page renders color emoji
  separator |           # drawn between the status items
  clock yes             # HH:mm
  date no               # yyyy-MM-dd
  padding 10            # gap between every item: padding/2, separator,
                        # padding/2 — just the padding when no separator
                        # is set; defaults to 1
  # A bare directive is one status item on its own:
  cpu                   # busy percentage
  memory                # used physical memory percentage (ram too)
  battery               # charge percentage
  print CPU             # literal text
  # Commands whose first line of output shows in the bar, refreshed
  # every couple of seconds; they run through cmd.exe, so pipes and
  # scripts work.
  exec "powershell -c \"[math]::Round((Get-Counter '\\Processor(_Total)\\% Processor Time').CounterSamples.CookedValue)\""
  # An item { ... } block groups several directives into one item —
  # padding inside it spaces the item's parts — and onclick { exec ... }
  # runs a command when the item is clicked:
  item {
    print CPU
    padding 1
    cpu
    print %
    onclick {
      exec taskmgr
    }
  }
  # item blocks nest: the children render after the parent's own parts,
  # separated by padding only — no separator unless the parent sets
  # one. separator and padding inside a parent item set the gap between
  # its children:
  item {
    item {
      print 🖥️
      onclick {
        exec control desk.cpl
      }
    }
    item {
      print 🔊
      exec volume.exe
      print %
    }
  }
}
```

Everything defaults to off: without a bar block the bar shows the
workspaces and tab titles only.

## State

Nothing is persisted between runs. Every start begins fresh: workspace 1 is
bound to the first display, workspace 2 to the second, and so on; new
windows join the workspace that is active on the display they open on.
Hidden windows never linger: on exit every managed window is shown again,
and a window hidden by its own app is unmanaged until it is shown again.

## Building

Requires the .NET 10 SDK on Windows:

```powershell
dotnet build i3vm4windows.sln
dotnet test i3vm4windows.sln
dotnet run --project src/i3vm4windows.App
```

From WSL you can use the Windows SDK directly:

```bash
"/mnt/c/Program Files/dotnet/dotnet.exe" build /mnt/c/workspace/i3vm4windows/i3vm4windows.sln
```

## Limitations / roadmap

- Switching to a workspace never renumbers anything: workspaces keep their
  numbers when they move between displays.
- Elevated windows cannot be tiled by a non-elevated process.
- Planned: keyboard resizing (i3-style grow/shrink hotkeys), floating windows,
  a status bar, and configuration of gaps and layout options.
