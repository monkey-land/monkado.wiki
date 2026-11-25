> **Preview SDK — PR #41, not yet released**
> Source: [Monkado `39bd2f6aae32`](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f).

# SDK overview

**On this page**

- [How a plugin runs](#how-a-plugin-runs)
- [Choose what to build](#choose-what-to-build)
- [Read one interaction](#read-one-interaction)
- [Understand the reference tables](#understand-the-reference-tables)
- [Version and compatibility](#version-and-compatibility)
- [Coverage and boundaries](#coverage-and-boundaries)
- [Next steps](#next-steps)


> **Preview SDK — PR #411, not yet released.** This branch adds approved reply,
> sticker, forward, channel, server, role, moderation and host-mediated media
> operations.

Build tools that run inside Monkado: inspect loaded app data, show native panels,
format a draft, or propose an app action for the user to approve. Plugins are
Rust code compiled to WebAssembly. Themes are declarative packages and do not
need a handler.

**Start here:** [Build your first plugin](Creating-a-Plugin).
For an existing plugin, use the [data reference](SDK-App-Data#app-data)
or [action reference](SDK-Outputs-and-Actions#outputs-and-host-actions).

## How a plugin runs

1. **Declare.** A manifest names your plugin, the actions users can run, and the
   capabilities it needs. The host validates the manifest before installation.
2. **Grant.** The user reviews and grants those capabilities when enabling the
   plugin. A supported capability is not automatically a granted capability.
3. **Invoke.** A user action or subscribed event starts a fresh Wasm instance on
   the extension worker. The host supplies JSON containing the action ID and
   permitted input data.
4. **Return.** Your handler returns one JSON result. The host validates its shape,
   capabilities, size and permitted action surface.
5. **Present or apply.** A foreground panel is displayed as native controls.
   App-changing proposals wait for the user to choose **Apply**. The Wasm instance
   is discarded; saved plugin state uses the separately granted storage field.

There is no persistent plugin process, network connection or render callback.
Reading a snapshot uses data Monkado already has; it does not fetch missing data.
See [runtime limits](API-and-Security-Reference#resource-and-privacy-limits) for the bounded
worker and [storage](SDK-Panels-and-Storage#storage-is-one-value-not-a-filesystem)
for state that survives invocations.

## Choose what to build

| Goal | Start with | Declare |
| --- | --- | --- |
| Show a tool in the extension panel | [First-plugin tutorial](Creating-a-Plugin) | A `panel` action; add only the capabilities its handler needs |
| Inspect the selected conversation | [Current context](SDK-Users-and-Relationships#appcontextsnapshot-current-account-and-selected-chat) | `app_context` |
| Inspect loaded messages | [Timeline](SDK-Messages#timelinesnapshot-and-messagesnapshot-loaded-messages) and [rich summaries](SDK-Messages#messagecontentsnapshot-bounded-rich-message-summaries) | `timeline`, `message_content`, or `message_details` for the fields needed |
| Inspect channels, members or roles | [Channel metadata](SDK-Channels-and-Guilds#channelmetadatasnapshot-loaded-channel-settings-threads-and-permissions) and [member details](SDK-Members-and-Roles#memberdetailssnapshot-loaded-guild-members-and-role-labels) | `channel_metadata` and/or `member_details` |
| Format the current draft | [Composer input](SDK-Inputs-and-Events#common-input-fields) and [replacement output](SDK-Outputs-and-Actions#every-output-field) | `composer` and a `composer` action |
| Open a conversation or native settings page | [Navigation actions](SDK-Outputs-and-Actions#open-conversations-profiles-and-search) | `navigation`; read grants remain separate |
| Open a reviewed external HTTPS URL in the browser | [External navigation (Preview)](SDK-Outputs-and-Actions#open-an-external-https-url-preview) | `external_navigation`; exact URL and native Apply/link confirmation required |
| Change scrolling or sound preferences | [Reading settings](SDK-Outputs-and-Actions#change-local-reading-settings) and [notification settings](SDK-Outputs-and-Actions#change-device-local-notification-settings) | `local_settings` or `notification_settings`; each change requires Apply |
| Send/edit messages, react, or manage threads | [App actions](SDK-Outputs-and-Actions#app-actions) | Separate write grants; native permissions and Apply |
| Manage channels, server settings, roles or members | [Channel/server actions](SDK-Outputs-and-Actions#channels-conversations-and-servers) and [roles/moderation](SDK-Outputs-and-Actions#roles-and-moderation) | `channel_control`, `server_control`, `role_control` or `moderation_control`; native permissions and Apply |
| Change your profile, status, relationships or audio | [App actions](SDK-Outputs-and-Actions#app-actions) | `account_control`, `relationship_control` or `audio_settings` |
| Join a call or control host-mediated devices/screen share | [App actions](SDK-Outputs-and-Actions#app-actions) | `voice_connect`, `camera_control`, `audio_settings` or `media_control`; explicit Apply |
| React to app changes | [App events](SDK-Inputs-and-Events#appeventkind-why-an-app-observer-ran) | `app_events`, the relevant data grants, and `data_events` for the event kinds that require it |
| Save plugin preferences | [Panels and storage](SDK-Panels-and-Storage#panels-and-storage) | `storage` |
| Configure a REST-only HTTP/HTTPS proxy before login | [API proxy](SDK-Outputs-and-Actions#api-proxy-preview) | Preview `api_proxy`, optional `storage`; device-wide narrow scope, no account data or calls |
| Publish a custom activity from a native editor | [Custom Rich Presence](SDK-Outputs-and-Actions#custom-rich-presence) | `rich_presence`, explicit panel actions, and `storage` for saved settings; activity sharing remains a separate user choice |
| Change the app's visual appearance | [Theme guide](Creating-a-Theme) and [appearance output](SDK-Outputs-and-Actions#every-output-field) | A declarative theme, or `appearance` for a plugin overlay |
| Animate an appearance while enabled | [Scheduled ticks](Creating-a-Plugin#scheduled-appearance-ticks) | One preview `tick` action and `appearance` |

For all names and consent rules, see the [capability reference](API-and-Security-Reference#capability-reference).
No SDK capability gives a plugin credentials, unrestricted files or a network API.
The preview `rich_presence` capability lets an explicit panel action or activation
contribute a bounded activity while the user's activity-sharing preference permits
publication. A plugin can restore its saved active configuration on account load;
disabling it revokes the contribution. Separately granted actions can propose sending
messages, editing profiles, managing threads and more; every operation requires
the user's Apply confirmation. Host actions expose only the operations listed
in the action reference.

## Read one interaction

A plugin declares an action with ID `show`, surface `panel`, and the `app_context`
capability. When the user runs it, a synthetic invocation could be:

```json
{
  "action": "show",
  "values": {},
  "app": {
    "context": {
      "connected": true,
      "channel": {"id": "20", "name": "general", "kind": 0}
    }
  }
}
```

A handler can return this complete result to display a native text panel:

```json
{"panel": [{"type": "text", "text": "Current conversation: general"}]}
```

No Apply step is needed for that panel. Reading the invocation or changing its
Rust value does not change the app.

A foreground action with the **separate** `local_notices` grant can instead return:

```json
{"effects": [{"type": "notice", "text": "Review complete."}]}
```

That result is a proposal. The host displays it and waits for **Apply** before
showing the notice. The host rechecks the plugin's permission and the originating
account/conversation context at that point. An event handler cannot return this
effect. See [host action rules](SDK-Outputs-and-Actions#rules-for-every-host-action).

The [first-plugin tutorial](Creating-a-Plugin#write-the-handler)
contains the complete Rust handler and manifest. These examples show the JSON
contract; they are not standalone packages.

## Understand the reference tables

| Term | Meaning |
| --- | --- |
| Wire field | The JSON key passed across the Wasm boundary |
| Rust type | The corresponding type exported by `monkado_extension_sdk` |
| Capability | A manifest permission that must also be granted by the user |
| Action ID | Your manifest's stable action name; received in `action` |
| Surface | Where the host can invoke an action: `panel`, `message`, `composer`, `activation`, `message_event`, `app_event`, preview `tick`, or the `user`, `channel`, `server` and `role` context menus |
| Snapshot | Bounded app data captured for one invocation, not a live object or fetch API |
| Effect | A validated proposal for an app operation; at most one per foreground result |
| Partial / truncated | Some data was not loaded or did not fit the stated bound |

Discord resource IDs (users, guilds, channels and messages) are decimal
**strings**, such as `"20"`, not JSON numbers. Plugin action and control IDs are
author-defined strings such as `"show"`.

A missing snapshot group means unavailable or ungranted; do not convert it to an
empty list. Individual optional fields can have other meanings: an absent
`guild_id` is normal for a direct message. Read that field's table before assigning
a default. An available empty list and an unknown list can mean different things.

Form values are strings too: `"true"` for a checkbox and `"100"` for a slider.
Use `value`, `parse_value`, and `storage_json` rather than assuming fields are
present. The [input reference](SDK-Inputs-and-Events#common-input-fields)
explains their return values and failure behavior.

## Version and compatibility

`api_version: 1` identifies the Wasm buffer/JSON ABI, not a Discord API version
or a promise that every host supports every field. The wiki's source banner
identifies the exact Monkado revision documented here. A merged source change
may not be in the installed release yet.

[Host discovery](SDK-Inputs-and-Events#hostinfo-discover-supported-names)
reports supported capability and event names. It does not report user grants.
A host rejects unsupported required manifest capabilities before your handler
runs, so discovery cannot make an incompatible manifest installable.

Treat optional fields as optional, and test against the host revision you plan
to support. Existing compiled plugins and rebuilding Rust source are different
compatibility questions: new struct fields can require updates to Rust literals
when you rebuild. Rich Presence uses a new opt-in `RichPresenceOutput` wrapper;
the original SDK `Output` struct-literal API stays unchanged. Its native
`ActivityPreview` element is a local preview, not evidence of live publication.

## Coverage and boundaries

The SDK exposes loaded conversation/server/member data, panels, themes, storage,
foreground navigation, messaging, reactions, read markers, thread/forum actions,
relationships, text profile edits, presence, reading/notification preferences,
audio processing/mixing and call controls. The preview adds message replies,
loaded stickers and forwards, a host attachment picker, channel administration,
channel/DM notification state, group/DM controls, server settings and emoji,
invites, roles, member moderation, host device selection and native screen-share
controls. These operations use the same permission checks, queues and failure
handling as native app actions.

It is not a complete Discord API. Poll voting and slash-command execution are
not generic SDK operations in this revision. File/device/screen choices stay in
native host UI: plugins cannot read arbitrary file paths or bytes, enumerate
private devices or capture frames. Snapshot reads do not fetch missing data, and
writes return no private service response to Wasm. Opening a settings page does
not expose unrelated controls.

## Next steps

- [Build and run your first plugin](Creating-a-Plugin).
- [Look up snapshot objects](SDK-App-Data#app-data).
- [Build a form and Save handler](SDK-Panels-and-Storage#complete-settings-panel-and-save-handler).
- [Diagnose import, execution or Apply failures](SDK-Troubleshooting).
- [Package and publish a reviewed extension](Publishing-to-the-Community-Catalog#creator-workflow).
