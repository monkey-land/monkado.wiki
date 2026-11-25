> **Preview SDK — PR #41, not yet released**
> Source: [Monkado `39bd2f6aae32`](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f).

# Members and roles

**On this page**

- [MemberDetailsSnapshot: loaded guild members and role labels](#memberdetailssnapshot-loaded-guild-members-and-role-labels)
- [MembersSnapshot: loaded people in this conversation](#memberssnapshot-loaded-people-in-this-conversation)
- [PresenceSnapshot and PresenceEntry: known status only](#presencesnapshot-and-presenceentry-known-status-only)


### MemberDetailsSnapshot: loaded guild members and role labels

Requires `member_details`, independently of `members` and `presence`. It uses the
fresh loaded member pane matching the selected fresh, readable guild channel.
It is absent without that pane, on disconnect/access loss, in DMs, or when the
remaining snapshot budget cannot hold it. It never searches members or loads
profiles/roles. The 6-KiB group budget includes item and nested-vector overhead;
the role catalog also has a 2-KiB collector sub-budget. Lists can reach byte limits
before item limits. Other groups can force additional member-row truncation or
omission of the whole group.

| Wire field | SDK Rust / JSON type | Meaning and absence | Reading from `members: &MemberDetailsSnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `String` / string | Selected channel whose member pane supplies the records. | `members.channel_id.as_str()` |
| `guild_id` | `String` / string | Matching guild ID. | `members.guild_id.as_str()` |
| `items` | `Vec<MemberDetailSnapshot>` / array | Up to 20 distinct loaded member records, further limited by bytes. | `members.items.first()` |
| `truncated` | `bool` / boolean | The loaded pane or resource limits leave members partial. | `members.truncated` |
| `roles` | `Option<Vec<MemberRoleSnapshot>>` / array or absent | Up to 32 distinct loaded guild role labels. Absent is unknown; `[]` is a known empty catalog. Not every member role ID must have a label in this partial catalog. | `members.roles.as_ref()` |
| `roles_truncated` | `bool` / boolean | Role catalog records were omitted by limits. | `members.roles_truncated` |

| Member wire field | SDK Rust / JSON type | Meaning and absence | Reading from `member: &MemberDetailSnapshot` |
| --- | --- | --- | --- |
| `user` | `UserSnapshot` / object | Loaded account ID and label. | `member.user.id.as_str()` |
| `nick` | `Option<String>` / string or absent | Loaded guild nickname if supplied. | `member.nick.as_deref()` |
| `display_name` | `String` / string | Nickname, else matching loaded profile's global name, else account label. Shared identity-label sanitization applies. | `member.display_name.as_str()` |
| `role_ids` | `Vec<String>` / array of strings | Up to 32 distinct loaded role IDs; not permission bitfields. | `member.role_ids.len()` |
| `roles_truncated` | `bool` / boolean | Member role IDs were omitted by limits. | `member.roles_truncated` |
| `profile` | `Option<MemberProfileSnapshot>` / object or absent | Only the already-loaded, nonlimited, successful profile matching this user and guild, when not loading. Absence is unknown, not a blank profile. | `member.profile.as_ref()` |

| Role wire field | SDK Rust / JSON type | Meaning | Reading from `role: &MemberRoleSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Role ID. | `role.id.as_str()` |
| `name` | `String` / string | Shared bounded identity label. | `role.name.as_str()` |
| `color` | `u32` / nonnegative integer | RGB value, 0 through `0xffffff`; no alpha. | `role.color` |
| `position` | `i32` / integer | Loaded role ordering value, not a complete hierarchy. | `role.position` |

| Profile wire field | SDK Rust / JSON type | Meaning and absence | Reading from `profile: &MemberProfileSnapshot` |
| --- | --- | --- | --- |
| `nick` | `Option<String>` / string or absent | Loaded server-profile nickname, using shared label sanitization. | `profile.nick.as_deref()` |
| `avatar` | `Option<String>` / string or absent | Valid loaded guild-avatar hash, at most 128 bytes; no image bytes or URL. | `profile.avatar.as_deref()` |
| `bio` | `String` / string | Loaded guild biography, capped at 1,024 UTF-8 bytes; controls removed except newline/tab. Empty means known empty. | `profile.bio.as_str()` |
| `pronouns` | `String` / string | Loaded pronouns, capped at 256 UTF-8 bytes with controls removed. | `profile.pronouns.as_str()` |
| `joined_at` | `Option<String>` / string or absent | Loaded join-time text, capped at 64 UTF-8 bytes with controls removed; unknown is absent. | `profile.joined_at.as_deref()` |

Nicknames and display/role labels use the collector's 128-byte sanitized label
limit (256-byte wire ceiling). No member credentials, notes, presence payloads,
connected accounts or global biography are included.

This complete synthetic foreground input shows a thread with unknown settings
and lock state plus one loaded member and role. No background observer grant is
needed merely to read the two groups from a foreground panel:

```json
{
  "action": "show",
  "values": {},
  "app": {
    "channel_metadata": {
      "channel_id": "100", "guild_id": "200", "topic_truncated": false,
      "thread": {"owner_id": "300", "message_count": 4,
        "archived": false, "locked": null, "pinned": true},
      "permissions": {"send_messages_in_threads": true, "manage_threads": null}
    },
    "member_details": {
      "channel_id": "100", "guild_id": "200", "items": [{
        "user": {"id": "300", "name": "Example"}, "nick": "Guild nickname",
        "display_name": "Guild nickname", "role_ids": ["400"], "roles_truncated": false,
        "profile": {"bio": "Loaded server bio", "pronouns": "they/them"}
      }],
      "truncated": true,
      "roles": [{"id": "400", "name": "Member", "color": 0, "position": 1}],
      "roles_truncated": false
    }
  }
}
```

The complete [Guild Inspector handler](https://github.com/monkey-land/monkado/blob/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/examples/extensions/guild-inspector/src/lib.rs)
and [manifest](https://github.com/monkey-land/monkado/blob/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/examples/extensions/guild-inspector/manifest.json) read these
objects, distinguish unknown from false, and return a bounded panel with the
first five member rows. The panel appears immediately; no host effect or Apply
is involved. Its separate `app_event` action requests `app_events`, `data_events`
and the same read grants, and returns empty output. It stores nothing and does
not fetch missing data.

### MembersSnapshot: loaded people in this conversation

Requires `members`. Guild entries come from the fresh, loaded member-list rows
for the selected channel. Direct conversations use their loaded recipients when
no such member list is present. This is not a server member search or full roster.

| Wire field | SDK Rust / JSON type | Meaning | Reading from `members: &MembersSnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `String` / string | Selected conversation to which this list belongs. | `members.channel_id.as_str()` |
| `items` | `Vec<UserSnapshot>` / array | Up to 100 distinct known user labels and IDs. No member roles or permission records are included. | `members.items.iter().map(\|user\| user.name.as_str())` |
| `truncated` | `bool` / boolean | Loaded rows do not cover the host's known member count, or a size/item limit was reached. | `members.truncated` |

### PresenceSnapshot and PresenceEntry: known status only

Requires `presence`, independently of `members`. Entries are drawn from the
selected fresh member-list scope or known statuses of loaded DM recipients.
No custom status text, activities or desktop/mobile session details are exposed.
A user with no entry has unknown/unsupplied presence, not necessarily offline.

| Group wire field | SDK Rust / JSON type | Meaning | Reading from `presence: &PresenceSnapshot` |
| --- | --- | --- | --- |
| `items` | `Vec<PresenceEntry>` / array | Up to 100 distinct user/status pairs. Users with unknown status are omitted. | `presence.items.iter().find(\|entry\| entry.user_id == "300")` |
| `truncated` | `bool` / boolean | Entries may be incomplete because of member coverage or size/item limits. `false` still does not prove every person's status is known. | `presence.truncated` |

| Entry wire field | SDK Rust / JSON type | Meaning | Reading from `entry: &PresenceEntry` |
| --- | --- | --- | --- |
| `user_id` | `String` / string | User whose known status is reported. | `entry.user_id.as_str()` |
| `status` | `String` / string | Current producer values: `online`, `idle`, `dnd` (Do Not Disturb), or `offline`. Bounded to 32 bytes; handle future strings without failing. | `entry.status == "online"` |
