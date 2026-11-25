> **Preview SDK — PR #41, not yet released**
> Source: [Monkado `39bd2f6aae32`](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f).

# Users and relationships

**On this page**

- [AppContextSnapshot: current account and selected chat](#appcontextsnapshot-current-account-and-selected-chat)
- [UserSnapshot and ChannelSnapshot: shared identity objects](#usersnapshot-and-channelsnapshot-shared-identity-objects)
- [AccountProfileSnapshot: the current account's loaded profile](#accountprofilesnapshot-the-current-accounts-loaded-profile)
- [RelationshipsSnapshot: loaded account relationships](#relationshipssnapshot-loaded-account-relationships)


### AppContextSnapshot: current account and selected chat

These fields need `app_context`. In the reading examples, `context` is the
borrowed group.

| Wire field | SDK Rust / JSON type | Meaning and presence | Reading it |
| --- | --- | --- | --- |
| `connected` | `bool` / boolean | Whether the app's Gateway connection is connected. It is not a guarantee that history is loaded or voice is connected. | `context.connected` |
| `user` | `Option<UserSnapshot>` / object or absent | Current account's user label and ID, when available. | `context.user.as_ref().map(\|user\| user.id.as_str())` |
| `channel` | `Option<ChannelSnapshot>` / object or absent | Selected chat/channel when connected and accessible. Missing on Home, disconnect or known access loss. | `context.channel.as_ref().map(\|channel\| channel.name.as_str())` |

### UserSnapshot and ChannelSnapshot: shared identity objects

These objects inherit the grant and scope of their containing group. For example,
`timeline` grants message-author labels; it does not also require `members`.
Names are labels, not stable identifiers or complete profiles. The desktop
removes control characters, keeps at most 128 UTF-8 bytes, and substitutes
`Unnamed` if the resulting label is blank. The wire validator allows at most
256 bytes; authors should not depend on a fixed display-name length.

| User wire field | SDK Rust / JSON type | Meaning | Reading from `user: &UserSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Required user or message-author ID. | `user.id.as_str()` |
| `name` | `String` / string | Required host-supplied display label. No avatar, roles, nickname record or credentials accompany it. | `user.name.as_str()` |

| Channel wire field | SDK Rust / JSON type | Meaning | Reading from `channel: &ChannelSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Required channel ID. | `channel.id.as_str()` |
| `guild_id` | `Option<String>` / string or absent | Server ID when this is a guild channel. Normally absent for direct conversations. | `channel.guild_id.as_deref()` |
| `name` | `String` / string | Required host-supplied channel label. | `channel.name.as_str()` |
| `kind` | `u8` / integer | Service channel-type number carried by the host. Its presence does not mean every operation is supported for that type. | `channel.kind == 1` |
| `parent_id` | `Option<String>` / string or absent | The category this channel sits under or, for a thread, its parent channel; absent when there is none or it is not viewable. | `channel.parent_id.as_deref()` |
| `position` | `i32` / integer | The channel's position among its siblings as the server orders them; `0` when unknown. Not an index into the directory. | `channel.position` |

The host recognizes these channel kinds. Keep a fallback for other `u8` values;
the snapshot contract does not reject an otherwise valid unknown kind.

| `kind` | Meaning |
| --- | --- |
| `0` | Server text channel |
| `1` | Direct message |
| `2` | Server voice channel, which can also have a text conversation |
| `3` | Group direct message |
| `4` | Server category |
| `5` | Announcement channel |
| `10` | Announcement-channel thread |
| `11` | Public thread, including a forum/media post |
| `12` | Private thread |
| `13` | Stage channel; shown as unimplemented by the native channel list |
| `14` | Directory channel; shown as unimplemented by the native channel list |
| `15` | Forum container |
| `16` | Media container |

### AccountProfileSnapshot: the current account's loaded profile

Requires `account_profile`, separately from `app_context`. The group is absent
while disconnected or when the current account is unavailable. It never fetches
a profile, and never contains email, phone, credentials, connections or billing.

| Wire field | SDK Rust / JSON type | Meaning and presence | Reading from `account: &AccountProfileSnapshot` |
| --- | --- | --- | --- |
| `user` | `UserSnapshot` / object | Current account ID and label. | `account.user.name.as_str()` |
| `avatar` | `Option<String>` / string or absent | Loaded avatar hash, at most 128 bytes; not image bytes or a URL. Absent when no avatar is known. | `account.avatar.as_deref()` |
| `profile` | `Option<OwnProfileSnapshot>` / object or absent | Loaded own-profile data matching this account; absent while unavailable, limited, loading, awaiting reload or failed. Absence does not mean a blank profile. | `account.profile.as_ref()` |

The nested `OwnProfileSnapshot` uses the same grant:

| Wire field | SDK Rust / JSON type | Meaning and presence | Reading from `profile: &OwnProfileSnapshot` |
| --- | --- | --- | --- |
| `display_name` | `Option<String>` / string or absent | Optional global display name, using shared identity-label sanitization (128 bytes in the collector; 256-byte wire limit). | `profile.display_name.as_deref()` |
| `bio` | `String` / string | Loaded biography, trimmed to 2,048 UTF-8 bytes; controls other than newline/tab removed. Empty means known empty. | `profile.bio.as_str()` |
| `pronouns` | `String` / string | Loaded pronouns, at most 256 UTF-8 bytes; empty means known empty. | `profile.pronouns.as_str()` |

### RelationshipsSnapshot: loaded account relationships

Requires `relationships`. The connected account's already-loaded lists are
projected without fetching missing rows. The group is absent if none of the
three lists is known. Names and IDs use `UserSnapshot`; no
notes, nicknames, presence, credentials or account connections are supplied.
An absent group is unavailable/ungranted. An empty list alone does not mean the
account has no friends, requests or restricted accounts: inspect the known flags
and `truncated` before drawing a conclusion.

| Wire field | SDK Rust / JSON type | Meaning | Reading from `relationships: &RelationshipsSnapshot` |
| --- | --- | --- | --- |
| `items` | `Vec<RelationshipSnapshot>` / array | Up to 100 loaded records, further limited by 4 KiB and the remaining snapshot budget. | `relationships.items.len()` |
| `truncated` | `bool` / boolean | Item/byte limits omitted records. Unloaded categories are reported separately by the known flags, not this flag. | `relationships.truncated` |
| `friends_known` | `bool` / boolean | The host knows the friend list; `false` means unavailable/unloaded. | `relationships.friends_known` |
| `requests_known` | `bool` / boolean | The host knows incoming/outgoing request lists. | `relationships.requests_known` |
| `restricted_known` | `bool` / boolean | The host knows blocked/ignored lists. | `relationships.restricted_known` |

| Record wire field | SDK Rust / JSON type | Meaning | Reading from `relationship: &RelationshipSnapshot` |
| --- | --- | --- | --- |
| `user` | `UserSnapshot` / object | Related account's ID and bounded label. | `relationship.user.name.as_str()` |
| `kind` | `RelationshipKind` / string | `friend`, `incoming_request`, `outgoing_request`, `blocked`, or `ignored`; Rust variants `Friend`, `IncomingRequest`, `OutgoingRequest`, `Blocked`, `Ignored`. | `relationship.kind == RelationshipKind::Friend` |

This complete synthetic input contains a known friend list and unavailable
request/restricted lists. No event observer grant is needed for a foreground
panel that reads these groups:

```json
{
  "action": "show",
  "values": {},
  "app": {
    "message_details": {
      "channel_id": "100",
      "items": [{
        "id": "200", "kind": 0, "mention_ids": [], "mentions_truncated": false,
        "mention_everyone": false, "attachments": [], "attachments_truncated": false,
        "reactions": [], "reactions_truncated": false
      }],
      "truncated": false
    },
    "relationships": {
      "items": [{"user": {"id": "300", "name": "Example"}, "kind": "friend"}],
      "truncated": false, "friends_known": true,
      "requests_known": false, "restricted_known": false
    }
  }
}
```

Declare `show` as `panel` and request `message_details` and `relationships`.
This complete handler displays available row counts immediately, without storage
or a host command requiring Apply. To observe invalidations separately, add an
`app_event` action plus `app_events` and `data_events`; keep its output passive.

```rust
use monkado_extension_sdk::{AppInvocation, AppOutput, Element, Output};

fn handle(input: AppInvocation) -> AppOutput {
    if input.app_event.is_some() || input.message_event.is_some()
        || input.invocation.action != "show"
    {
        return AppOutput::default();
    }
    let mut panel = Vec::new();
    if let Some(app) = input.app {
        if let Some(details) = app.message_details {
            panel.push(Element::Text { text: format!("Loaded message details: {}{}",
                details.items.len(), if details.truncated { " (partial)" } else { "" }) });
        }
        if let Some(relationships) = app.relationships {
            panel.push(Element::Text { text: format!("Loaded relationships: {}{}",
                relationships.items.len(), if relationships.truncated { " (partial)" } else { "" }) });
        }
    }
    if panel.is_empty() {
        panel.push(Element::Text { text: "Requested data is unavailable.".into() });
    }
    AppOutput { output: Output { panel, ..Default::default() }, ..Default::default() }
}
monkado_extension_sdk::export!(handle);
```
