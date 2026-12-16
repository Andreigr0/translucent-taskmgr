# Translucent Task Manager

A [Windhawk](https://windhawk.net) mod that gives the whole Windows 11 Task Manager an acrylic backdrop,
including the pages drawn with GDI (Processes, Performance, App history, Startup apps, Users, Details,
Services), which stay opaque with the stock Mica.

| Light | Dark |
| --- | --- |
| ![Processes, light](screenshots/light-processes.png) | ![Processes, dark](screenshots/dark-processes.png) |
| ![Performance, light](screenshots/light-performance.png) | ![Performance, dark](screenshots/dark-performance.png) |
| ![Details, light](screenshots/light-details.png) | ![Details, dark](screenshots/dark-details.png) |

## Install

Install it from Windhawk (search for "Translucent Task Manager"), or create a new mod in Windhawk and paste
[`translucent-taskmgr.wh.cpp`](translucent-taskmgr.wh.cpp) into it.

Requires Windows 11 22H2 or later. Transparency effects must be on (Settings > Personalization > Colors).
Like every acrylic window, it turns opaque while inactive.

If the mod is enabled while Task Manager is open, it finds the page shown through Task Manager's symbols. Should they
be unavailable and the window be minimized, maximized or snapped, the header of that page becomes transparent after
the next page switch. Disabling the mod puts Task Manager back as it was, except:
- until Task Manager is restarted, the page backgrounds no longer follow theme changes;
- list views given the system colours in place of "default" after a live theme switch keep them until Task
  Manager sets their colours again.

Settings:
- **Background opacity, %**: how much of the theme colour covers the acrylic, for the whole window (lists,
  charts, navigation, header, title bar), 0 (none) to 100 (opaque), default 20. Text and icons stay opaque. Applied at once.
- **XAML row font** (on by default): uses Segoe UI Variable for rows in Processes, Details and Services.
  Changing the setting immediately remeasures names for the new font.

Shift+mouse wheel scrolls the lists horizontally.

Do not combine it with other mods that restyle Task Manager, such as
[translucent-windows](https://windhawk.net/mods/translucent-windows) (it sets the backdrop and frame of the same
window) or [task-manager-modernizer](https://windhawk.net/mods/task-manager-modernizer) (it repaints the same lists).

## How it works

- The GDI pages live in a layered child window (`NativeHWNDHost`) that Task Manager only fades in. It is kept
  at opacity 1: invisible, but still the layer that receives mouse input over the XAML islands. Every GDI
  window inside it (DirectUI grids, list views, Performance charts) is painted into a 32-bit buffer instead,
  its alpha is rebuilt (list background becomes a translucent tint), and it is copied into the main window,
  whose extended DWM frame keeps per-pixel alpha.
- Scroll bars follow the style of Settings. Windows still handles scrolling, dragging and keyboard input.
- A click on a DirectUI list keeps its scroll position: DirectUI nudges it by a pixel or two on selection,
  which shows as the rows jittering.
- `ExtTextOutW` calls are captured as glyph runs and drawn with Direct2D after the alpha is rebuilt.
  If captured text keeps failing to reach the page, the affected control falls back to greyscale GDI text.
- The XAML parts (page backgrounds, header strip, Settings) are made transparent when a page of the content
  `Frame` is loaded (found through `NavigationControl::ContentFrame` in Task Manager's symbols).
- The main window's client area is cleared by the mod itself, so screen capture does not show Task Manager's
  original white fill under the XAML islands.

## License

[MIT](LICENSE)
