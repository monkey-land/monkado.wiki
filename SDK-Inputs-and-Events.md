> **Preview SDK — PR #41, not yet released**
> Source: [Monkado `39bd2f6aae32`](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f).

# Invocation and events

**On this page**

- [Choose an input type](#choose-an-input-type)
- [Common input fields](#common-input-fields)
- [Additional wrapper fields](#additional-wrapper-fields)
- [HostInfo: discover supported names](#hostinfo-discover-supported-names)
- [Message event fields](#message-event-fields)
- [AppEventKind: why an app observer ran](#appeventkind-why-an-app-observer-ran)


An invocation is one call to your handler. The host chooses a declared action,
collects the data that action is allowed to receive, and starts a fresh Wasm
instance. Local variables do not survive the call. Use the separately granted
`storage` field when your plugin needs to remember something.

### Choose an input type

| SDK input | Use it for | How to read the action |
| --- | --- | --- |
| `Invocation` | Message tools, composer tools, panels and activation | `input.action` |
| `EventInvocation` | Those actions plus live message events | `input.invocation.action` |
| `AppInvocation` | Those actions plus app snapshots and app change events | `input.invocation.action` |
| `ExtendedAppInvocation` | `AppInvocation` plus queries, account settings, folders and tracked action results | `input.invocation.invocation.action` |
| `TickInvocation` | Preview `tick` actions, or a mixed tick/panel handler | `input.invocation.action` |
| `MenuInvocation` | `AppInvocation` plus the user, channel or server a context-menu action was chosen on | `input.invocation.invocation.action` |
| `MessageActionInvocation` | `AppInvocation` plus the IDs of the message a `message` action was chosen on | `input.invocation.invocation.action` |

The wrappers keep the original `Invocation` fields unchanged. Their `invocation`
field is a Rust convenience: JSON stays flat. There is no JSON object named
`invocation`, and there is no input field named `surface`. Use `action` to route
the call to the handler for the action ID in your manifest.

### Common input fields

The examples in this table use `i: &Invocation`. For a wrapper, set
`let i = &input.invocation;` first.

| Wire field | SDK Rust / JSON type | Meaning and when supplied | Reading it |
| --- | --- | --- | --- |
| `action` | `String` / string | Required manifest action ID, such as `show` or `format-draft`. It is not the action's display label. | `i.action == "show"` |
| `selected_message` | `Option<String>` / string or null | Text of the message chosen by the user. Requires `selected_message` and a `message` action. Its IDs arrive separately in `selected_message_ref`. | `i.selected_message.as_deref()` |
| `composer` | `Option<String>` / string or null | The current draft for a `composer` action with the `composer` grant. An empty draft is `Some("")`, not `None`. | `i.composer.as_deref()` |
| `storage` | `Option<String>` / string or null | The plugin's last saved opaque UTF-8 value for this account (device-wide for the narrow `api_proxy` plugin). Requires `storage`; absent when nothing has been saved. The worker reloads it before execution. | `i.storage_json::<u64>()` if your plugin stores a JSON number |
| `values` | `BTreeMap<String, String>` / object of string values | Current form values when a panel button invokes an action. Keys are input element IDs. Initial tool/panel opens normally have an empty map; reactive events always do. | `i.value("name")` or `i.parse_value::<bool>("enabled")` |
| `double_clicked` | `bool` / boolean, default `false` | True when the host routed a double click on an interface row or dock item, or Enter on the focused row or dock item; single clicks and Space leave it false. Panel button activations leave it false. | `i.double_clicked` |

`values` holds strings even for typed controls: a checkbox supplies `"true"` or
`"false"`, a slider supplies a decimal integer string, and a select supplies the
chosen option string. Missing input and an empty string differ. `parse_value`
returns `Ok(None)` for missing input, `Ok(Some(value))` for valid input, and `Err`
for malformed input. Your handler must check any allowed numeric range.

Each value is at most 4 KiB of UTF-8, with at most 64 keys. Storage has a 1 MiB
disk ceiling, but the whole invocation must fit the smaller 256 KiB serialized
input limit. JSON escaping and the other fields count toward that limit.
`storage_json` reports invalid saved JSON as an error; it does not reset it.

A panel button starts a new invocation using its ID as `action`. It receives
current form values and granted storage, but does not inherit the original
selected message or draft. App data, when available, is collected again.

This complete handler reads a draft and returns its character count in a panel.
Declare `count` as a `composer` action and request `composer`. A panel response
does not need an extra capability.

```rust
use monkado_extension_sdk::{Element, Invocation, Output};

fn handle(input: Invocation) -> Output {
    if input.action != "count" {
        return Output::default();
    }
    let text = match input.composer.as_deref() {
        Some(draft) => format!("Your draft has {} characters.", draft.chars().count()),
        None => "No draft was supplied.".into(),
    };
    Output { panel: vec![Element::Text { text }], ..Default::default() }
}

monkado_extension_sdk::export!(handle);
```

### Additional wrapper fields

These fields are at the top level of the JSON object too. Absent fields decode
to `None`. New optional fields are omitted by the host when unavailable; the
common optional fields above may instead be serialized as `null`.

| Wire field | SDK Rust / JSON type | Meaning and when supplied | Reading it |
| --- | --- | --- | --- |
| `host` | `Option<HostInfo>` / object or absent | Public host support information, injected on every current-host invocation without a grant. Available through `AppInvocation`; absent on older hosts. It contains supported names, not user grants. | `input.host.as_ref().is_some_and(\|host\| host.supports("message_content"))` |
| `message_event` | `Option<MessageEvent>` / object or absent | Live message change. Available in `EventInvocation` and `AppInvocation`; requires `message_events` and the `message_event` surface. | `input.message_event.as_ref()` |
| `app` | `Option<AppSnapshot>` / object or absent | Independently granted [app data](SDK-App-Data#app-data). Available in `AppInvocation`. The desktop supplies snapshots to foreground actions and app events; activation and message events do not currently receive them. | `input.app.as_ref().and_then(\|app\| app.timeline.as_ref())` |
| `app_event` | `Option<AppEventKind>` / string or absent | Why the host scheduled an app observer. Requires `app_events` and the `app_event` surface. Available in `AppInvocation`. | `input.app_event == Some(AppEventKind::Connection)` |
| `queries` | `Option<QuerySnapshot>` / object or absent | Latest bounded native query state; requires `data_queries`. Available through `ExtendedAppInvocation`. | `input.queries.as_ref().and_then(\|q\| q.profile.as_ref())` |
| `messaging_settings` | `Option<MessagingSettingsSnapshot>` / object or absent | Loaded account messaging privacy preferences; requires `messaging_settings`. | `input.messaging_settings.as_ref()` |
| `guild_folders` | `Option<GuildFoldersSnapshot>` / object or absent | Loaded versioned server-folder layout; requires `guild_folders`. | `input.guild_folders.as_ref()` |
| `action_result` | `Option<ActionResult>` / object or absent | Apply admission result for `tracked_app_action`; requires `action_feedback`. | `input.action_result.as_ref()` |
| `selected_message_ref` | `Option<SelectedMessageRef>` / object or absent | `channel_id`, `message_id`, `author_id` and, in servers, `guild_id` of the message a `message` action was chosen on. Sent with `selected_message` under the same grant; absent on older hosts and on panel callbacks. Available through `MessageActionInvocation`. Use it to propose actions on that exact message, such as `send_reply`, `set_message_pinned` or `delete_message`. | `input.selected_message_ref.as_ref().map(\|m\| &m.message_id)` |
| `menu_target` | `Option<MenuTarget>` / object tagged by `kind` or absent | For `user`, `channel`, `server` and `role` actions only, and always present for them: `{"kind":"user","user_id","guild_id"?,"channel_id"?}`, `{"kind":"channel","channel_id","guild_id"?}`, `{"kind":"server","guild_id"}` or `{"kind":"role","guild_id","role_id","user_id"?,"name","color"}`. Role actions appear when a role in a member's profile is right-clicked; `user_id` is that member, and `name` and `color` (`0xRRGGBB`, `0` for none) are what its chip shows. Requires `context_menus`. Other targets carry IDs only; read details through your other grants. Available through `MenuInvocation`. | `match &input.menu_target { Some(MenuTarget::User { user_id, .. }) => …, _ => … }` |
| `tick_ms` | `Option<u64>` / integer or absent | Elapsed milliseconds since this plugin was enabled for the session. Present only on preview `tick` calls through `TickInvocation`. | `input.tick_ms` |

A tick is completion-paced with a 250 ms minimum delay and runs only when the shared
extension worker is idle. It receives the flattened base invocation plus `tick_ms`;
granted storage may be read, but values, message/composer context and app snapshots are
absent. Scheduling pauses after an invocation error until disable/re-enable.

### HostInfo: discover supported names

Current hosts inject this public, fixed support catalog into every Wasm call;
no capability is required and no account data is present. `AppInvocation.host`
is `None` on older hosts. `Invocation`/`EventInvocation` handlers continue to
ignore this additional wire field. SDK support names are strings so future names
can be inspected without decoding a newer capability/event enum.

| Wire field | SDK Rust / JSON type | Meaning | Reading from `host: &HostInfo` |
| --- | --- | --- | --- |
| `api_version` | `u32` / integer | Current buffer/JSON ABI version, `1`. | `host.api_version` |
| `sdk_revision` | `u32` / integer | Current discovery schema revision, `1`; not a release or protocol compatibility claim. | `host.sdk_revision` |
| `capabilities` | `Vec<String>` / array of strings | Host-supported capability names (58 currently), not this plugin's granted capabilities. | `host.supports("rich_presence")` |
| `app_events` | `Vec<String>` / array of strings | Host-supported app-event names (21 currently), not an event subscription or delivery guarantee. | `host.supports_event("typing")` |
| `interface_tweaks` | `Vec<String>` / array of strings, empty on older hosts | Interface tweak names this host honors: `static_typing_indicator`, `plain_profiles`, `expanded_roles`, `hidden_request_counts`, `one_ping_per_direct_message`, `hidden_blocked_messages`, `hidden_profile_notes`, `large_stream_preview`, `double_click_reply_edit`. | `host.supports_tweak("expanded_roles")` |

A supported capability still needs to be declared and explicitly granted. Older
hosts reject unknown required manifest capabilities **before** a handler can run;
discovery cannot bypass installation validation. Use a compatible manifest to
inspect support, and handle missing `host` without assuming support.

This complete synthetic input shows the current support catalog without any
account snapshot or grant-dependent data:

```json
{
  "action": "show",
  "values": {},
  "host": {
    "api_version": 1,
    "sdk_revision": 1,
    "capabilities": [
      "api_proxy",
      "rich_presence",
      "relationship_control",
      "account_control",
      "audio_settings",
      "voice_connect",
      "camera_control",
      "message_send",
      "message_manage",
      "reactions_control",
      "read_state_control",
      "threads_control",
      "channel_control",
      "server_control",
      "role_control",
      "moderation_control",
      "media_control",
      "action_feedback",
      "data_queries",
      "messaging_settings",
      "guild_folders",
      "message_content",
      "forum_data",
      "conversation_activity",
      "channel_metadata",
      "member_details",
      "selected_message",
      "composer",
      "storage",
      "deleted_messages",
      "image_sharing",
      "appearance",
      "message_events",
      "app_context",
      "channel_directory",
      "timeline",
      "members",
      "presence",
      "voice_state",
      "read_state",
      "local_settings",
      "notification_settings",
      "navigation",
      "local_notices",
      "clipboard_write",
      "voice_control",
      "app_events",
      "account_profile",
      "guild_directory",
      "channel_details",
      "data_events",
      "message_details",
      "relationships",
      "external_navigation",
      "context_menus",
      "interface_tweaks",
      "interface_ui",
      "start_screen"
    ],
    "app_events": [
      "ready",
      "navigation",
      "context",
      "connection",
      "voice",
      "settings",
      "account",
      "channels",
      "members",
      "presence",
      "read_state",
      "message_details",
      "relationships",
      "threads",
      "roles",
      "permissions",
      "recovered",
      "reactions",
      "pins",
      "typing",
      "polls"
    ]
  }
}
```

### Message event fields

Declare at most one action with `surface: "message_event"` and request
`message_events`. Eligible changes come from the active, accessible conversation
after the host accepts them into its timeline. Updates and deletes require an
already-loaded message. History loads, search results and other conversations
do not generate this event. Ephemeral messages are excluded. An active DM or
private channel can supply ordinary message text after this grant.

In the following table, `event` is a borrowed `MessageEvent`.

| Wire field | SDK Rust / JSON type | Meaning and when supplied | Reading it |
| --- | --- | --- | --- |
| `kind` | `MessageEventKind` / string | Required: `create`, `update` or `delete`. Rust variants are `Create`, `Update`, `Delete`. | `event.kind == MessageEventKind::Create` |
| `channel_id` | `String` / string | Required ID of the active conversation. | `event.channel_id.as_str()` |
| `message_id` | `String` / string | Required ID of the affected message. | `event.message_id.as_str()` |
| `author_id` | `Option<String>` / string or absent | Required for create; may be absent on update; always absent on delete. Missing author means unknown, not the current user. | `event.author_id.as_deref()` |
| `content` | `Option<String>` / string or absent | Required for create; supplied on update when a text patch is included; always absent on delete. At most 16 KiB of UTF-8. | `event.content.as_deref()` |

An update without `content` says nothing about text. `"content": ""` explicitly
reports empty text. A delete never contains the deleted text. Message events
contain no attachments, embeds or raw Gateway payload. Oversized events are
skipped rather than cut into incomplete text.

This is a complete synthetic update input. It reports an empty text patch, while
leaving the author unknown:

```json
{
  "action": "on-message",
  "values": {},
  "message_event": {
    "kind": "update",
    "channel_id": "100",
    "message_id": "200",
    "content": ""
  }
}
```

Event handlers must leave `panel` and `effects` empty. They cannot replace the
draft or enable activation-only features. Separately granted `storage` and
`appearance` remain available. Show information through a separate user-invoked
panel action.

This handler counts delivered creates and displays the count on `show`. Request
`message_events` and `storage`; declare `on-message` as `message_event` and
`show` as `panel`. It saves only a number, not message content or identifiers.
Invalid saved JSON is preserved instead of silently replaced.

```rust
use monkado_extension_sdk::{Element, EventInvocation, MessageEventKind, Output};

fn handle(input: EventInvocation) -> Output {
    let count = match input.invocation.storage_json::<u64>() {
        Ok(value) => value.unwrap_or(0),
        Err(_) => return Output::default(),
    };
    if input.invocation.action == "on-message" {
        let mut output = Output::default();
        if input.message_event.as_ref().is_some_and(|event| {
            event.kind == MessageEventKind::Create
        }) && output.set_storage_json(&count.saturating_add(1)).is_err() {
            return Output::default();
        }
        return output;
    }
    if input.invocation.action == "show" && input.message_event.is_none() {
        return Output {
            panel: vec![Element::Text { text: format!("Delivered creates: {count}") }],
            ..Default::default()
        };
    }
    Output::default()
}

monkado_extension_sdk::export!(handle);
```

### AppEventKind: why an app observer ran

Declare at most one `app_event` action and request `app_events`. Each call can
include the snapshot groups permitted by your other grants. `app_events` alone
does not grant the current user's identity, conversation text or settings.

| JSON value | Rust variant | Meaning |
| --- | --- | --- |
| `ready` | `AppEventKind::Ready` | Observation has started for the current plugin/account state, including after enable or observer reset. It can occur more than once. |
| `navigation` | `AppEventKind::Navigation` | The selected conversation changed, including moving to or from Home. |
| `connection` | `AppEventKind::Connection` | The app's Gateway connection state changed. It does not describe the voice transport. |
| `context` | `AppEventKind::Context` | Loaded-data readiness, history/member freshness or access changed. This is not a notification for every message edit, member change or read-state change. |
| `voice` | `AppEventKind::Voice` | The current call identity, phase, local controls, screen-share state or tracked participants changed. |
| `settings` | `AppEventKind::Settings` | An exposed local reading or device-local notification preference changed; each snapshot requires its own grant. |
| `account` | `AppEventKind::Account` | Account identity or loaded own profile may have changed; additionally requires `data_events` and `account_profile`. |
| `channels` | `AppEventKind::Channels` | Joined guilds, visible channels or selected-channel details may have changed; additionally requires `data_events` and at least one of `guild_directory`, `channel_directory`, `channel_details`, `channel_metadata`. |
| `members` | `AppEventKind::Members` | Loaded selected-channel members may have changed; additionally requires `data_events` and either `members` or `member_details`. |
| `presence` | `AppEventKind::Presence` | Known selected-context statuses may have changed; additionally requires `data_events` and `presence`. |
| `read_state` | `AppEventKind::ReadState` | Selected-channel read/mention state may have changed; additionally requires `data_events` and `read_state`. |
| `message_details` | `AppEventKind::MessageDetails` | Loaded selected-message metadata may have changed; additionally requires `data_events` and either `message_details` or `message_content`. |
| `relationships` | `AppEventKind::Relationships` | Loaded friends, requests or restricted-account lists may have changed; additionally requires `data_events` and `relationships`. |
| `threads` | `AppEventKind::Threads` | Loaded selected-context thread/post metadata may have changed; additionally requires `data_events` and either `channel_metadata` or `forum_data`. |
| `roles` | `AppEventKind::Roles` | Loaded member role/catalog data may have changed; additionally requires `data_events` and `member_details`. |
| `permissions` | `AppEventKind::Permissions` | Selected-context permissions may have changed, including loss of data access; additionally requires `data_events` and at least one of `channel_metadata`, `member_details`, `forum_data`, `conversation_activity`, `message_content`. |
| `recovered` | `AppEventKind::Recovered` | The host observed accepted recovery/resynchronization; reread current groups, which may still be absent or partial. Additionally requires `data_events` and at least one of `channel_metadata`, `member_details`, `forum_data`, `conversation_activity`, `message_content`; this is not replay of missed events. |
| `reactions` | `AppEventKind::Reactions` | An accepted selected-message reaction change may affect loaded data; requires `data_events` and `conversation_activity`. Reaction summaries still need `message_details`. |
| `pins` | `AppEventKind::Pins` | Selected-channel loaded pin data may have changed; requires `data_events` and `conversation_activity`. |
| `typing` | `AppEventKind::Typing` | Selected-channel typing indicators may have changed or expired; requires `data_events` and `conversation_activity`. |
| `polls` | `AppEventKind::Polls` | A loaded message's poll-presence marker may have changed; requires `data_events` and `message_content`. This is not a poll vote/results stream. |

The fifteen detailed reasons are opt-in: `data_events` requires `app_events`,
and each reason also needs its corresponding read grant. Existing observers
without `data_events` receive only the original six reasons. These are
invalidation hints from observed app updates, not raw service events or payload
patches. Rejected or no-op updates may also produce a hint. Permission changes may invalidate data without supplying a replacement.

Treat the event as a reason to inspect the supplied snapshot, not as a complete
change log. Pending detailed changes of the same kind are coalesced per plugin.
The snapshot is taken when the call is dispatched, so it can reflect several changes. There is no
periodic timer or persistent plugin process. The [app-data example](SDK-App-Data#app-data) safely
distinguishes app events from its foreground display action.

Both reactive surfaces have empty `values`, no selected message and no composer.
They share a queue of at most 32 pending calls and 64 KiB, with at most 10 event
calls started per second. Overload, account/conversation changes, permission loss
and disabling can discard work. Delivery is best effort: events may be skipped,
and duplicate creates are not an exactly-once counting source. All handlers still
use the usual memory, input/output and execution-fuel limits.
