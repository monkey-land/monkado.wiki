> **Preview SDK — PR #41, not yet released**
> Source: [Monkado `39bd2f6aae32`](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f).

# Publish to the community catalog

## Creator workflow

1. Keep source and license in a public Git repository. Use the standalone Rust
   [Message Delete Protector source](https://github.com/monkey-land/monkado/blob/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/extensions/plugins/message-delete-protector/src/lib.rs) and the
   [SDK](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/extensions/sdk).
   The [SDK authoring guide](Creating-a-Plugin#test-and-develop-locally)
   covers native handler tests, typed panel values and JSON storage helpers; the v1
   exports and existing plugin source remain compatible. For reactive plugins,
   use [Message Counter](https://github.com/monkey-land/monkado/blob/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/examples/extensions/message-counter/src/lib.rs) and the
   [message-event guide](Creating-a-Plugin#reactive-message-plugins).
   [App Toolbox](https://github.com/monkey-land/monkado/blob/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/examples/extensions/app-toolbox/src/lib.rs) demonstrates app
   snapshots and user-confirmed host actions.
2. Build a Wasm module implementing the version 1 ABI documented by the starter.
   No native binary, installer, Git hook or build script runs on an end user's
   computer. Other languages can implement the same Wasm buffer/JSON contract.
3. Package the manifest and Wasm bytes (or declarative theme) as a single JSON
   file. Test through Import with synthetic `--demo` conversations first; catalog browsing
   may download public GitHub content.
4. Add the package and reproducible source/build instructions under `extensions/`
   in a pull request; CI validates it. After merge, a workflow pins `catalog.json`
   to the merged commit, recording immutable package URLs, byte lengths and SHA-256
   hashes. See the [extensions README](https://github.com/monkey-land/monkado/blob/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/extensions/README.md) for exact commands.
5. Maintainers review each listed version, its capabilities and the source to
   artifact relationship. A catalog checksum identifies reviewed bytes; it is
   not a signature or a guarantee that code is harmless. Updates need review too.

The in-app catalog reads `extensions/catalog.json` from this repository's `main`
branch. A new entry is listed only after it is merged and the catalog is pinned. Empty catalogs
are valid; imports allow development before a release is listed.

## Shop previews

Catalog entries may include a short `description` (at most 256 characters and
1,024 UTF-8 bytes, without control characters) and a `preview` object:

```json
{
  "preview": {
    "url": "https://example.org/releases/v1/preview.png",
    "sha256": "<64 hexadecimal SHA-256 digits>",
    "download_bytes": 12345
  }
}
```

Use an original or licensed PNG/JPEG screenshot showing the theme or plugin in
use. Pin its URL to an immutable release or source commit, then record the exact
file size and digest. Prefer a 16:9 image; the shop preserves its aspect ratio.
Offline demo theme fixtures show palette thumbnails using their actual colors. Clicking a demo
or installed theme thumbnail previews its full appearance in the normal app, with
Back to themes and Customize actions. Demo themes can be customized without installing
them first; saving creates an editable local copy and preserves the original package.
Remote themes download only when installed; installed themes can be previewed or
customized through the existing flow. Normal builds embed no extension or theme packages.
Editor-created themes may embed a separate local card cover; it replaces the palette
illustration and is center-cropped to 16:9. It is not a catalog preview URL and does
not change the conversation background.
The protector shows a deleted-row illustration. Other entries without an image
remain valid and show a built-in illustration.
Previews describe the listed version, including when an installed version has
an update available; they are creator-provided, not proof of compatibility.

Only visible shop cards request previews. Images use the credential-free,
public-IP-pinned HTTPS downloader with a five-second deadline and must match their
own hash and byte count. Preview loading does not block shop actions; an action
cancels preview-only work before starting.
Decoding runs on the existing cancellable worker: at most 256 KiB compressed,
4,096 pixels per edge, 4,194,304 source pixels, and 32 MiB decoder allocation
budget. Only a static image is decoded; thumbnails shrink to at most 640 x 360.
Missing, invalid or unavailable images fall back without blocking installation.
The UI retains at most eight thumbnails (at most 7,372,800 RGBA bytes), clears
changed-image metadata and releases them with its extension runtime state.
There is no preview disk cache, telemetry, new dependency, or plugin permission.
