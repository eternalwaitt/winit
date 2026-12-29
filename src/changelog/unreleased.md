The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

The sections should follow the order `Added`, `Changed`, `Deprecated`,
`Removed`, and `Fixed`.

Platform specific changed should be added to the end of the section and grouped
by platform name. Common API additions should have `, implemented` at the end
for platforms where the API was initially implemented. See the following example
on how to add them:

```md
### Added

- Add `Window::turbo()`, implemented on X11, Wayland, and Web.
- On X11, add `Window::some_rare_api`.
- On X11, add `Window::even_more_rare_api`.
- On Wayland, add `Window::common_api`.
- On Windows, add `Window::some_rare_api`.
```

When the change requires non-trivial amount of work for users to comply
with it, the migration guide should be added below the entry, like:

```md
- Deprecate `Window` creation outside of `EventLoop::run`

  This was done to simply migration in the future. Consider the
  following code:

  // Code snippet.

  To migrate it we should do X, Y, and then Z, for example:

  // Code snippet.

```

The migration guide could reference other migration examples in the current
changelog entry.

## Unreleased

### Added

- On Wayland, add `Clipboard::load_bytes` to read an offered MIME type through the window's existing data device.
- On Wayland, emit `WindowEvent::Occluded` when the compositor suspends or resumes the window
  (xdg-shell v6 `suspended` state).
- On Wayland, add `WindowExtWayland::notify_presentation_paused`, which lets winit commit a
  suspended window's configures while the application isn't presenting.
- On macOS, add the opt-in `macos-quit-as-close` feature to review native Quit requests through window close handlers and return normally from `run_app_on_demand`.
- Add `Ime::DeleteSurrounding`, implemented on macOS, for input that replaces text before the cursor.
- On macOS, with `macos-quit-as-close`, add `take_quit_request` to tell a Quit from a window's close button, including a Quit that arrived while no event loop ran.
- On macOS, with `macos-quit-as-close`, keep a quit Apple Event's sender waiting for the application's answer instead of replying "User canceled" (-128) at once, and add `reply_to_quit_request` to decline it.
- On Wayland and X11, emit `WindowEvent::CursorMoved` while files are dragged over the window, and
  `WindowEvent::CursorLeft` when they leave without a drop.

### Fixed

- On Windows, fix runaway window growth when dragging across monitors with
  different DPI scale factors.
- On macOS, show the accent picker when a letter key is held, and replace the typed letter with the choice.
- On macOS, don't redraw synchronously from `drawRect:` while a scale factor change is still
  queued, which crashed OpenGL applications when a display was unplugged.
- On macOS, stop the accent picker from leaving the held letter in front of the choice when it marks that letter while open.
- On macOS, let the next key press through after a click commits IME text.
- On Wayland, bind outputs and seats announced at runtime only after a round trip, so one the
  compositor added and removed while the event loop was not running no longer closes the connection.
- On Windows, keep a window within its minimum and maximum size when the system moves it, as
  it does when the window's monitor is disconnected.
- On Windows, fix the classic title bar and border flashing over a window as it leaves fullscreen.
