> **Preview SDK — PR #41, not yet released**
> Source: [Monkado `39bd2f6aae32`](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f).

# Channels and guilds

**On this page**

- [GuildDirectorySnapshot: loaded joined servers](#guilddirectorysnapshot-loaded-joined-servers)
- [ChannelDetailsSnapshot: selected-channel metadata and permissions](#channeldetailssnapshot-selected-channel-metadata-and-permissions)
- [ChannelMetadataSnapshot: loaded channel settings, threads and permissions](#channelmetadatasnapshot-loaded-channel-settings-threads-and-permissions)
- [ChannelDirectorySnapshot: loaded channel list](#channeldirectorysnapshot-loaded-channel-list)
- [ForumDataSnapshot: loaded sibling posts and threads](#forumdatasnapshot-loaded-sibling-posts-and-threads)


### GuildDirectorySnapshot: loaded joined servers

Requires `guild_directory`. This is a bounded view of already-loaded joined
servers while connected, not server discovery or a permission/member directory.

| Wire field | SDK Rust / JSON type | Meaning | Reading from `guilds: &GuildDirectorySnapshot` |
| --- | --- | --- | --- |
| `items` | `Vec<GuildSnapshot>` / array | Up to 100 distinct loaded joined servers, limited further by bytes. Empty means no eligible loaded rows. | `guilds.items.iter().find(\|guild\| guild.id == "100")` |
| `truncated` | `bool` / boolean | Item or byte limits omitted entries. No stable ordering is promised. | `guilds.truncated` |

| Guild wire field | SDK Rust / JSON type | Meaning | Reading from `guild: &GuildSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Joined server ID. | `guild.id.as_str()` |
| `name` | `String` / string | Bounded server label, using the shared identity-label rules. | `guild.name.as_str()` |
| `icon` | `Option<String>` / string or absent | Loaded server icon hash, at most 128 bytes; absent when none is known. Not a URL or image bytes. | `guild.icon.as_deref()` |

### ChannelDetailsSnapshot: selected-channel metadata and permissions

Requires `channel_details`, independently of `channel_directory` and `members`.
Only the connected, accessible, fresh selected channel is eligible. Home,
disconnect, stale metadata or access loss omit the group. Permissions describe
the current snapshot; they do not authorize a future action or guarantee success.

| Wire field | SDK Rust / JSON type | Meaning and presence | Reading from `details: &ChannelDetailsSnapshot` |
| --- | --- | --- | --- |
| `channel` | `ChannelSnapshot` / object | Selected channel identity. | `details.channel.name.as_str()` |
| `parent_id` | `Option<String>` / string or absent | Loaded category or parent channel ID, when present and viewable. | `details.parent_id.as_deref()` |
| `position` | `i32` / integer | Loaded channel ordering value; not an index into a complete directory. | `details.position` |
| `last_message_id` | `Option<String>` / string or absent | Loaded last-message ID, supplied only with readable history; absent when unknown or unauthorized. No message content is included. | `details.last_message_id.as_deref()` |
| `message_count` | `Option<u32>` / nonnegative integer or absent | Service-supplied loaded count when available and history is readable; not a computed full-history count. | `details.message_count` |
| `recipients` | `Vec<UserSnapshot>` / array | Up to 32 loaded DM/group-DM recipients; empty for channels without loaded recipients. No member fetch occurs. | `details.recipients.len()` |
| `recipients_truncated` | `bool` / boolean | Known recipient rows were omitted by item/byte limits. | `details.recipients_truncated` |
| `can_send` | `bool` / boolean | Current host permission to send in this channel. | `details.can_send` |
| `can_read_history` | `bool` / boolean | Current host permission to read this channel's message history. | `details.can_read_history` |

For example, a detailed channel invalidation may carry this complete synthetic
input. It is not a message event; the empty recipient list belongs to a guild
channel, and no last-message ID is disclosed without history access:

```json
{
  "action": "on-app",
  "values": {},
  "app_event": "channels",
  "app": {
    "channel_details": {
      "channel": {"id": "100", "guild_id": "200", "name": "general", "kind": 0},
      "position": 0,
      "recipients": [],
      "recipients_truncated": false,
      "can_send": true,
      "can_read_history": false
    }
  }
}
```

Declare `on-app` as `app_event`, `show` as `panel`, and request `app_events`,
`data_events`, `channel_details`. This complete handler reads fresh details for
its foreground panel and leaves background output empty. A returned panel is
shown immediately; there is no host command requiring Apply.

```rust
use monkado_extension_sdk::{AppInvocation, AppOutput, Element, Output};

fn handle(input: AppInvocation) -> AppOutput {
    if input.app_event.is_some() || input.message_event.is_some()
        || input.invocation.action != "show"
    {
        return AppOutput::default();
    }
    let text = input.app.as_ref()
        .and_then(|app| app.channel_details.as_ref())
        .map_or_else(|| "Channel details unavailable".into(), |details| {
            format!("{}: sending allowed = {}", details.channel.name, details.can_send)
        });
    AppOutput {
        output: Output { panel: vec![Element::Text { text }], ..Default::default() },
        ..Default::default()
    }
}
monkado_extension_sdk::export!(handle);
```

### ChannelMetadataSnapshot: loaded channel settings, threads and permissions

Requires `channel_metadata`, independently of `channel_details`. Only a connected,
fresh, viewable and readable selected **guild** channel is eligible. DMs, Home,
access loss, stale state or insufficient snapshot space omit the group. Nothing
fetches channel settings or post details automatically. In particular, ordinary
channel selection often leaves topic, slowmode and NSFW unknown: they come from
the already-loaded settings record, which also requires current permission to
open that channel's settings.

| Wire field | SDK Rust / JSON type | Meaning and absence | Reading from `metadata: &ChannelMetadataSnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `String` / string | Selected guild channel ID. | `metadata.channel_id.as_str()` |
| `guild_id` | `String` / string | Owning guild ID. | `metadata.guild_id.as_str()` |
| `parent` | `Option<ChannelSnapshot>` / object or absent | Loaded, viewable parent in the same guild; absent when unknown or inaccessible. | `metadata.parent.as_ref()` |
| `category` | `Option<ChannelSnapshot>` / object or absent | Loaded, viewable category in the same guild, found at most two parent links above the selected channel. | `metadata.category.as_ref()` |
| `topic` | `Option<String>` / string or absent | Already-loaded settings topic, at most 2,048 UTF-8 bytes with controls removed except newline/tab. Empty means known empty; absent means unavailable. | `metadata.topic.as_deref()` |
| `topic_truncated` | `bool` / boolean | The loaded topic exceeded the collector's byte limit. | `metadata.topic_truncated` |
| `slowmode_seconds` | `Option<u32>` / nonnegative integer or absent | Loaded settings value, 0 through 21,600 seconds; zero means known disabled, absent means unknown. | `metadata.slowmode_seconds` |
| `nsfw` | `Option<bool>` / boolean or absent | Loaded settings flag; absent differs from false. | `metadata.nsfw` |
| `thread` | `Option<ThreadMetadataSnapshot>` / object or absent | Present for a selected thread kind (10 through 12); its fields may still be unknown. Absent for other channel kinds. | `metadata.thread.as_ref()` |
| `permissions` | `BTreeMap<ChannelPermission, Option<bool>>` / object of boolean-or-null values | Loaded permission decisions, not raw permission bitfields or guarantees that an action can run. `true` allows, `false` denies, `null` or a missing key is unknown. | `metadata.permissions.get(&ChannelPermission::ManageThreads).copied().flatten()` |

`ChannelPermission` keys are `view_channel`, `read_message_history`,
`send_messages`, `send_messages_in_threads`, `attach_files`, `embed_links`,
`add_reactions`, `mention_everyone`, `use_external_emojis`, `use_external_stickers`,
`use_application_commands`, `manage_channels`, `manage_messages`, `manage_roles`,
`manage_threads`, `create_public_threads`, `create_private_threads`, `manage_webhooks`,
`connect`, `speak`, `stream`, `mute_members`, `deafen_members`, `move_members`,
`use_vad`, and `pin_messages`. Rust variants use PascalCase, for example
`SendMessagesInThreads` and `UseVad`. Check optional values before acting on them.

| Thread wire field | SDK Rust / JSON type | Meaning and absence | Reading from `thread: &ThreadMetadataSnapshot` |
| --- | --- | --- | --- |
| `owner_id` | `Option<String>` / string or absent | Already-loaded post owner ID. | `thread.owner_id.as_deref()` |
| `message_count` | `Option<u32>` / nonnegative integer or absent | Loaded channel count, not a full-history count. | `thread.message_count` |
| `archived` | `Option<bool>` / boolean or null | Loaded post archival flag; null means no loaded post decision. | `thread.archived` |
| `locked` | `Option<bool>` / boolean or null | Loaded post lock flag; null differs from false. | `thread.locked` |
| `pinned` | `Option<bool>` / boolean or null | Loaded post pin flag; null differs from false. | `thread.pinned` |

### ChannelDirectorySnapshot: loaded channel list

Requires `channel_directory`. Visibility does not imply permission to read a
channel's message history, and the directory is not a list of every channel on
Discord. In the examples, `directory` is the borrowed group.

| Wire field | SDK Rust / JSON type | Meaning | Reading it |
| --- | --- | --- | --- |
| `items` | `Vec<ChannelSnapshot>` / array | Distinct loaded, visible channel records. Every channel of the focus server comes first, up to 250 records within its own 48-KiB budget; up to 100 records from other servers and direct conversations then fill the shared 10-KiB budget. The focus server is the server of the dock item an `interface_click` names (its `guild_id`), otherwise the `guild_id` of the selected dock item in the plugin's last restated interface, otherwise the server of the natively selected channel. No ordering is promised beyond the focus server coming first; each item carries `parent_id` and `position` so plugins sort it themselves. | `directory.items.iter().find(\|channel\| channel.id == "100")` |
| `truncated` | `bool` / boolean | The collector stopped because a list or byte limit was reached, for the focus server or the rest. | `directory.truncated` |

### ForumDataSnapshot: loaded sibling posts and threads

Requires `forum_data`. A fresh, readable selected guild text/announcement/forum/
media parent (kind 0/5/15/16), or a thread under such a parent, is eligible only
when both selected channel and parent are viewable/readable in the same guild.
No directory/archive fetch occurs. Only accessible, readable child threads
already resident in the channel list are supplied; archive-only rows are not
loaded on behalf of the plugin. At most 10 posts / 6 KiB, further reduced by
remaining global snapshot space. Unsupported selected kinds or access loss omit
the group. Forum tags are not retained by this API and have no fabricated fields.

| Group field | SDK Rust / JSON type | Meaning | Reading from `forum: &ForumDataSnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `String` / string | Selected parent or thread ID. | `forum.channel_id.as_str()` |
| `guild_id` | `String` / string | Matching guild. | `forum.guild_id.as_str()` |
| `parent_id` | `String` / string | Parent whose loaded children are summarized. | `forum.parent_id.as_str()` |
| `posts` | `Vec<ForumPostSnapshot>` / array | At most 10 resident readable child threads, not all service posts. | `forum.posts.len()` |
| `truncated` | `bool` / boolean | Loading/paging state or limits leave the list partial. | `forum.truncated` |

| Post field | SDK Rust / JSON type | Meaning | Reading from `post: &ForumPostSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Thread/post ID. | `post.id.as_str()` |
| `name` | `String` / string | Shared sanitized label, at most 128 bytes. | `post.name.as_str()` |
| `kind` | `u8` / integer | Thread kind 10, 11 or 12. | `post.kind` |
| `message_count` | `Option<u32>` / integer or null | Loaded count, unknown when null. | `post.message_count` |
| `owner_id` | `Option<String>` / string or absent | Loaded post owner when known. | `post.owner_id.as_deref()` |
| `archived` | `Option<bool>` / boolean or null | Loaded post flag, or true when present in an accessible loaded archive page. Unknown differs from false. | `post.archived` |
| `locked` | `Option<bool>` / boolean or null | Loaded post flag, otherwise unknown. | `post.locked` |
| `pinned` | `Option<bool>` / boolean or null | Loaded post flag, otherwise unknown. | `post.pinned` |
| `followed` | `Option<bool>` / boolean or null | Loaded follow state; not proof of private-thread membership. | `post.followed` |
