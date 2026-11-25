> **Preview SDK — PR #41, not yet released**
> Source: [Monkado `39bd2f6aae32`](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f).

# Panels and storage

**On this page**

- [The ten element types](#the-ten-element-types)
- [IDs and panel limits](#ids-and-panel-limits)
- [How a button receives form values](#how-a-button-receives-form-values)
- [Storage is one value, not a filesystem](#storage-is-one-value-not-a-filesystem)
- [Complete settings panel and Save handler](#complete-settings-panel-and-save-handler)


A panel is a list of native controls returned by your handler. Monkado renders
those controls; the plugin does not run while they are drawn. Editing a field
changes the panel's local form values. A **panel button** runs another declared
action with those values. It does not automatically approve a host action that
the next result proposes.

### The ten element types

Every element is a JSON object with a `type` tag. Supply every field listed in
the middle column. The same names are fields of the corresponding Rust `Element`
variant; unknown fields are rejected by the host.

| JSON `type` / Rust variant | Fields | Display or input behavior |
| --- | --- | --- |
| `text` / `Text` | `text`: string, at most 4 KiB. | Plain wrapping text. It may be empty or contain newlines; it is not HTML or executable markup. |
| `heading` / `Heading` | `text`: nonempty string, at most 128 bytes, no control characters. | A native heading. |
| `separator` / `Separator` | None. | A visual divider. |
| `row` / `Row` | `children`: array of elements. | Places children in a horizontal row that wraps when needed. |
| `button` / `Button` | `id`: action ID; `label`: display text. | Invokes the manifest's `panel` action with this exact ID. |
| `text_input` / `TextInput` | `id`, `label`, `value`: initial string, at most 4 KiB. | A single-line text field. The native editor limits typing to 1,024 characters; submitted values also have the 4 KiB byte limit. |
| `checkbox` / `Checkbox` | `id`, `label`, `checked`: initial boolean. | Returns the string `"true"` or `"false"`. |
| `select` / `Select` | `id`, `label`, `options`: string array; `value`: initial selected string. | A dropdown. `value` must exactly match one option. |
| `slider` / `Slider` | `id`, `label`, `min`, `max`, `value`: signed 32-bit integers. | An integer slider with `min < max` and an initial value in the inclusive range. Returns a decimal string. |

Control labels are nonempty, at most 128 UTF-8 bytes, and contain no control
characters. Dropdowns have 1 through 32 unique nonempty options, each at most
128 bytes without control characters. A label is what the user sees; an ID is
what your code uses.

`activity_preview` / `ActivityPreview { presence: Box<CustomRichPresence> }` renders a read-only native activity card. It requires `rich_presence`, validates the same bounded fields as publication, and never starts network work. See [Custom Rich Presence](SDK-Outputs-and-Actions#custom-rich-presence).

### IDs and panel limits

Give every button and input a unique ID across the **whole panel**, including
nested rows. A button cannot reuse an input ID. IDs contain lowercase ASCII
letters, digits and hyphens, begin with a letter or digit, and are at most 64
bytes. Windows device names such as `con`, `nul`, `com1` and `lpt1` are reserved.
Spaces, underscores and uppercase letters are not allowed.

A button ID must also name a manifest action with `"surface": "panel"`.
Input IDs do not need manifest actions. A plugin may declare at most 16 actions.
Panels contain at most 64 elements in total, including rows and their children,
with at most eight nested row levels. The full result still shares the 256 KiB
serialized output budget. Byte limits count UTF-8 bytes, not visible letters.

### How a button receives form values

1. A user opens a foreground action, and its output supplies a panel.
2. Monkado initializes each input from `value` or `checked` and keeps edits locally.
   Typing, selecting, dragging and checking do not call your handler.
3. Clicking a button creates a fresh invocation whose `action` is the button ID.
   Input IDs become keys in `values`; all values are strings. The button itself
   does not add a value.
4. The worker loads the latest granted storage and runs a fresh Wasm instance.
   Panel callbacks have no previous `selected_message` or `composer` text.
   App-aware callbacks receive a freshly rebuilt, separately granted snapshot.
5. The next output replaces the displayed result and initializes its new form.
   Storage and appearance can take effect immediately; an `effects` proposal
   still waits for the host's Apply button.

For example, checking `enabled` and setting `limit` to 4 before clicking `save`
produces an invocation like this (storage and other granted fields may be added):

```json
{"action":"save","values":{"enabled":"true","limit":"4"}}
```

Use `input.value("name")` to read `Option<&str>` without allocating. Use
`input.parse_value::<bool>("enabled")` or `input.parse_value::<i32>("limit")`
for typed inputs. `Ok(None)` means the ID was absent; `Ok(Some(value))` means
parsing succeeded; `Err(_)` means malformed text. Boolean parsing accepts
`"true"` and `"false"`, not `"1"`, `"yes"` or an empty string. Integer parsing
does not enforce your slider range: check it in the handler too.

The invocation allows at most 64 form entries, each with a valid ID and at most
4 KiB of string data, within the shared 256 KiB input budget. Treat missing and
invalid values explicitly; do not silently turn either into a saved preference.

### Storage is one value, not a filesystem

The `storage` capability gives this plugin one opaque UTF-8 string for the
current account. Each non-null `output.storage` replaces the **whole** saved
value. Omit it to leave storage alone. To store multiple settings, encode one
JSON object yourself; Monkado does not merge object fields for you.

For example, this is a complete output that saves a JSON object inside the
storage string:

```json
{"storage":"{\"enabled\":true,\"limit\":4}"}
```

`input.storage_json::<T>()` returns `Ok(None)` if there is no saved value,
`Ok(Some(value))` for valid JSON of type `T`, and `Err(_)` for invalid or
incompatible JSON. An empty stored string is an error, not missing storage.
`output.set_storage_json(&value)` serializes into the same string field. If
serialization fails, it leaves that output field unchanged; it does not itself
write to disk. The host writes it only after accepting the complete result.

Save from foreground actions or separately granted message/app event handlers.
Activation receives saved storage for restoring settings, but this build ignores
storage returned from activation. It also does not display an activation panel.
An ordinary panel action is the appropriate place for a settings editor.

The disk ceiling is 1 MiB per plugin, but storage also travels through the
256 KiB invocation/output buffers alongside other fields. Nested JSON escaping
counts toward that smaller practical limit; keep settings small. Each call gets
a fresh instance, so globals are not persistent storage. Disabling or logging out
clears the account's extension data; cleanup failures are reported and retried.
Re-enabling starts fresh. Storage
is ordinary local data, not encrypted secret storage; never put credentials in it.

### Complete settings panel and Save handler

This example stores **plugin preferences**, not Monkado's reading settings. It
requests only `storage`; changing the app's reading preferences instead requires
a `local_settings` host proposal and Apply.

Use this complete manifest:

```json
{
  "api_version": 1,
  "id": "panel-settings",
  "name": "Panel Settings Example",
  "version": "1.0.0",
  "author": "Example Author",
  "license": "MIT",
  "source": "https://example.com/panel-settings",
  "kind": "plugin",
  "capabilities": ["storage"],
  "actions": [
    {"id":"show","label":"Open plugin settings","surface":"panel"},
    {"id":"save","label":"Save plugin settings","surface":"panel"}
  ]
}
```

In a copied example workspace, add the plugin as a workspace member and use this
`Cargo.toml`. The parent workspace already defines these two dependencies.

```toml
[package]
name = "panel-settings"
version = "1.0.0"
edition = "2024"
publish = false

[lib]
crate-type = ["cdylib"]

[dependencies]
serde.workspace = true
monkado-extension-sdk.workspace = true
```

Put this complete handler in `src/lib.rs`:

```rust
use monkado_extension_sdk::{Element, Invocation, Output};

#[derive(Default, serde::Serialize, serde::Deserialize)]
struct Settings {
    enabled: bool,
    limit: i32,
}

fn note(text: &str) -> Output {
    Output {
        panel: vec![Element::Text { text: text.into() }],
        ..Default::default()
    }
}

fn form(settings: &Settings) -> Output {
    Output {
        panel: vec![
            Element::Checkbox {
                id: "enabled".into(), label: "Enable summaries".into(),
                checked: settings.enabled,
            },
            Element::Slider {
                id: "limit".into(), label: "Maximum items".into(),
                min: 0, max: 10, value: settings.limit,
            },
            Element::Button { id: "save".into(), label: "Save preferences".into() },
        ],
        ..Default::default()
    }
}

fn handle(input: Invocation) -> Output {
    match input.action.as_str() {
        "show" => {
            let settings = match input.storage_json::<Settings>() {
                Ok(None) => Settings::default(),
                Ok(Some(value)) if (0..=10).contains(&value.limit) => value,
                _ => return note("Saved preferences are invalid; nothing was overwritten."),
            };
            form(&settings)
        }
        "save" => {
            let enabled = match input.parse_value::<bool>("enabled") {
                Ok(Some(value)) => value,
                _ => return note("Choose whether summaries are enabled."),
            };
            let limit = match input.parse_value::<i32>("limit") {
                Ok(Some(value)) if (0..=10).contains(&value) => value,
                _ => return note("Choose a maximum from 0 through 10."),
            };
            let settings = Settings { enabled, limit };
            let mut output = form(&settings);
            if output.set_storage_json(&settings).is_err() {
                return note("Preferences could not be encoded; nothing was saved.");
            }
            output.panel.push(Element::Text { text: "Preferences saved.".into() });
            output
        }
        _ => Output::default(),
    }
}

monkado_extension_sdk::export!(handle);
```

Open **Open plugin settings**, edit the controls, then click **Save preferences**.
The save action returns both the updated form and its new storage string. The
host commits storage before presenting the returned success text; there is no
extra Apply step for plugin storage. Opening the manifest's save action directly
without form values shows a validation message instead of changing storage.
Invalid saved data is reported on open, without an automatic reset or overwrite.

Use the [local development commands](Creating-a-Plugin#test-and-develop-locally)
to test your copied example. Because adding a workspace member changes the
lockfile, first run `cargo check -p panel-settings` from `examples/extensions/`
in your development copy. Review and commit the updated `Cargo.lock`, then build
and package this plugin from the same directory:

```powershell
cargo build --locked --release --target wasm32-unknown-unknown -p panel-settings
python ../../extensions/pack.py panel-settings/manifest.json target/wasm32-unknown-unknown/release/panel_settings.wasm packages/panel-settings.monkado-extension
```

For a larger working panel with app
proposals, read [App Toolbox](https://github.com/monkey-land/monkado/blob/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/examples/extensions/app-toolbox/src/lib.rs).
