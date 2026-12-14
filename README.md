# Tauri Plugin: Move to Applications

Moves a macOS Tauri app into `/Applications` when it runs from somewhere it
cannot update itself, in the style of
[LetsMove](https://github.com/potionfactory/LetsMove).

`tauri-plugin-updater` replaces the running bundle in place, which fails when
the app runs from:

- a read-only volume, such as a mounted disk image, or
- a freshly downloaded copy macOS has
  [translocated](https://developer.apple.com/forums/thread/724969) to a
  read-only, randomized path. Apps opened straight from a quarantined disk
  image are translocated too.

When the first window opens from such a place, the plugin asks over it, as a
sheet, whether to move the app. It asks at most once per process. If the user
agrees it:

1. copies the bundle into `/Applications`, replacing an older or quarantined
   copy there, and asking for an administrator password only if the user
   cannot write there,
2. removes the quarantine flag from the copy,
3. quits, ejects the disk image it ran from (only if it ran from an attached
   disk image), and relaunches the app from `/Applications`.

If `/Applications` already holds a same-or-newer copy without quarantine,
nothing is copied, but the app still quits, ejects the disk image and
relaunches that copy.

The original is left where it is: removing it from `~/Downloads` would make
macOS ask the user to let the app into their Downloads folder.

## Platform support

| Platform      | Support |
|---------------|---------|
| macOS         | Yes     |
| Linux/Windows | No-op: `needsMove()` is `false`, `moveToApplicationsFolder()` rejects |
| iOS/Android   | No      |

The plugin is desktop-only.

## Installation

Pin both to the same commit:

```toml
[dependencies]
tauri-plugin-move-to-applications = { git = "https://github.com/dash-chat/tauri-plugin-move-to-applications", rev = "<commit>" }
```

```sh
pnpm add github:dash-chat/tauri-plugin-move-to-applications#<commit>
```

The JS bindings in `dist-js` are not committed; the package's `prepare` script
builds them on install. pnpm 10 and later skip dependency build scripts unless
allowed, so allow the git tarball in `pnpm-workspace.yaml`:

```yaml
allowBuilds:
  tauri-plugin-move-to-applications-api@https://codeload.github.com/dash-chat/tauri-plugin-move-to-applications/tar.gz/<commit>: true
```

On macOS the launch prompt is shown with `tauri-plugin-dialog`, so the app must
register `tauri_plugin_dialog::init()` itself, as below.

## Usage

```rust
tauri::Builder::default()
    .plugin(tauri_plugin_dialog::init())
    .plugin(tauri_plugin_move_to_applications::init(
        tauri_plugin_move_to_applications::Prompt {
            title: "Move to Applications?".into(),
            message: "My App can only update itself from your Applications folder.".into(),
            move_button: "Move to Applications".into(),
            cancel_button: "Not Now".into(),
        },
    ))
```

If you use `tauri-plugin-single-instance`, register it first, so that opening
a second copy from the disk image focuses the running app instead.

Allow the commands in your capability:

```json
"permissions": ["move-to-applications:default"]
```

`default` allows both commands. To allow or deny them one by one, use
`move-to-applications:allow-needs-move`, `allow-move-to-applications-folder`,
`deny-needs-move` and `deny-move-to-applications-folder`.

Users who choose "Not Now" can still move the app later, for example when an
update is available:

```ts
import { needsMove, moveToApplicationsFolder } from 'tauri-plugin-move-to-applications-api';

if (await needsMove()) {
  await moveToApplicationsFolder(); // quits and relaunches on success
}
```

`moveToApplicationsFolder()` quits the app when it succeeds. It resolves without
moving anything if the user cancels the administrator password prompt, and
rejects if the copy fails or, on macOS, if the app does not need moving.

## Testing

`cargo test` covers the copy, and that a destination folder the user cannot
write to falls back to the administrator prompt. The tests only run on macOS.
To try the whole flow, build a signed DMG, mark it quarantined
(`xattr -w com.apple.quarantine "00c1;$(printf %x $(date +%s));Safari;" App.dmg`),
open it and launch the app from the mounted image.

## License

MIT, see [LICENSE](LICENSE).
