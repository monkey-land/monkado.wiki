> **Preview SDK — PR #41, not yet released**
> Source: [Monkado `39bd2f6aae32`](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f).

# Test and package an extension

**On this page**

- [Build and package](#build-and-package)
- [Test and develop locally](#test-and-develop-locally)
- [Install and remove](#install-and-remove)


## Build and package

Step 3: open a terminal in `examples/extensions/` and run:

```powershell
rustup target add wasm32-unknown-unknown
cargo build --locked --release --target wasm32-unknown-unknown -p app-toolbox
python ../../extensions/pack.py app-toolbox/manifest.json target/wasm32-unknown-unknown/release/app_toolbox.wasm packages/hello-context.monkado-extension
```

The build creates `target/wasm32-unknown-unknown/release/app_toolbox.wasm`.
`pack.py` prints the package path, byte count and SHA-256, and creates
`packages/hello-context.monkado-extension`. It combines compiled Wasm and the
manifest into one JSON package. Python is an authoring tool, not an end-user
dependency. The package filename may differ from the manifest ID.

If you set `CARGO_TARGET_DIR`, use that build directory in the Wasm path passed
to `pack.py`; Cargo will not necessarily write into this example's `target/`.

Step 4: return to the repository root and start the offline app:

```powershell
cargo run --locked -p monkado -- --demo
```

Step 5: in **Settings > Extensions**, import
`examples/extensions/packages/hello-context.monkado-extension`, review the
`app_context` grant and enable it. On the **Hello Context** card, choose **Open tool**, then
**Show current channel**. It displays
the selected synthetic channel, or the unavailable-context message. Import alone
does not grant permissions or execute the plugin.

Success means the native panel shows `You are in ... (ID ...).` or
`No accessible channel is selected.` Neither result sends a message. If the tool
is missing or reports an error, use the [troubleshooting checklist](SDK-Troubleshooting).

After editing the handler, rebuild and repackage, then import the new package and
review its grants again. Replacing Rust source alone does not update an installed
Wasm module.

For an unchanged example, use its own manifest and matching compiled filename:
`app_toolbox.wasm`, `guild_inspector.wasm`, `conversation_inspector.wasm`,
`message_counter.wasm`, or `message_delete_protector.wasm`.

## Test and develop locally

Step 6: append this offline test to the tutorial handler:

```rust
#[test]
fn missing_channel_is_handled() {
    use monkado_extension_sdk::{dispatch_typed, serde_json, AppOutput, Element};
    let bytes = dispatch_typed(br#"{"action":"show"}"#, handle).unwrap();
    let output: AppOutput = serde_json::from_slice(&bytes).unwrap();
    assert!(matches!(&output.output.panel[0], Element::Text { text }
        if text == "No accessible channel is selected."));
}
```

Run from the repository root:

```powershell
cargo test --manifest-path examples/extensions/Cargo.toml --workspace --locked
cargo clippy --manifest-path examples/extensions/Cargo.toml --workspace --all-targets --locked -- -D warnings
```

Expect the `missing_channel_is_handled` test to pass. A passing native test proves
this handler can decode the synthetic input and return the expected text; it does
not prove Wasm imports, fuel limits or native UI behavior.

`dispatch` handles `Invocation`; `dispatch_typed` supports wrappers. Both exercise
JSON decoding/encoding and the 256 KiB I/O bound without raw pointers. Errors are
`InputTooLarge`, `InvalidInput`, `OutputTooLarge` and `InvalidOutput`. Host checks
for permissions, panels, imports and fuel remain separate.

For the **unchanged repository examples**, also run:

```powershell
cargo build --manifest-path examples/extensions/Cargo.toml --workspace --locked --release --target wasm32-unknown-unknown
cargo build --manifest-path extensions/Cargo.toml --workspace --locked --release --target wasm32-unknown-unknown
cargo run --locked --release -p extensions --example sdk_check -- examples/extensions/target/wasm32-unknown-unknown/release extensions/target/wasm32-unknown-unknown/release
```

`sdk_check` runs committed packages and rebuilt modules through the offline host
sandbox. It expects the original example behavior, so it is not a test runner for
the modified Hello Context plugin. It reports sizes/timings and validates proposals
without touching an account, clipboard or call. SDK CI runs these checks.

The separate compatibility check uses an immutable compiled App Toolbox package
from source commit `3d94c76228d9f2918fa8d22e78f40233ae4f90dc`, rather than rebuilding
it against today's SDK:

```powershell
cargo run --locked --release -p extensions --example legacy_sdk_check
```

It exercises old foreground snapshots and five old data-event variants in the
real offline Wasm sandbox, and rejects newer event kinds against the original
manifest before execution. See [fixture provenance](https://github.com/monkey-land/monkado/blob/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/crates/extensions/tests/fixtures/sdk-legacy/README.md).
This check does not test install/enable/disable/reload or account lifecycle.

Generate Rust API docs with:

```powershell
cargo doc --manifest-path examples/extensions/Cargo.toml --locked -p monkado-extension-sdk --no-deps
```

## Install and remove

Themes and plugins are published together from [`extensions/`](https://github.com/monkey-land/monkado/blob/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/extensions/README.md)
in this repository. Opening Settings > Themes or Extensions checks its shared catalog
on the existing worker. Normal builds embed no package payloads; bundled examples
remain available only as demo/test fixtures. Demo catalog refresh, previews and
selected catalog installs use the same public repository downloads as normal builds.
An identical bundled fixture with the approved ID and hash is reused without a download.
Catalog packages, plugin source and previews have one canonical copy in `extensions/`;
tests and demos read it directly. Runtime catalog refresh reads the catalog published
from `main`.
The last valid catalog and installed packages remain available offline. Refresh
retries immediately. Catalog changes add/remove available choices and mark
installed updates; they never install, update or delete packages automatically.
A refresh shows a spinner without disabling local controls; choosing a local action
cancels a pending catalog/thumbnail request.
Updating an inactive theme preserves the current selection. Locally created or
imported packages are never replaced by catalog updates.

Enable downloads the selected, hash-pinned package after its capabilities have
been accepted. Updates are manual and require renewed capability consent.
Import selects a local `.monkado-extension` JSON package. An import is unreviewed;
importing alone does not grant it capabilities or execute it.

Disable stops accepting results immediately, then removes Monkado's downloaded
package, temporary files and extension data. A failure to remove files is shown
and cleanup is retried on the next load. Re-enabling requires downloading or
importing the package again and starts with fresh extension settings. Monkado
never deletes the creator's Git repository, the user's imported original, or an
exported theme/image source.

Plugin grants and data belong to the signed-in account, except the narrow
`api_proxy` connection plugin described below. Logout invalidates
plugin results, drains bounded in-flight work and clears that account's extension data. Theme selection is a device
preference. There is no periodic background polling or automatic package update.
