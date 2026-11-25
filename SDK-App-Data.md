> **Preview SDK — PR #41, not yet released**
> Source: [Monkado `39bd2f6aae32`](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f).

# App data



| Resource | Fields |
| --- | --- |
| [Users and relationships](SDK-Users-and-Relationships) | Current account, user identity and relationships |
| [Channels and guilds](SDK-Channels-and-Guilds) | Joined servers, channels, permissions and forum posts |
| [Messages](SDK-Messages) | Loaded messages, embeds, attachments, pins and typing |
| [Members and roles](SDK-Members-and-Roles) | Loaded members, role labels and known presence |
| [Voice and read state](SDK-Voice-and-Read-State) | Current call, unread state and mention counts |
| [Settings](SDK-Settings) | Reading preferences, notifications, audio and own status |

### Extended query and account snapshots

`ExtendedAppInvocation` flattens `AppInvocation` and adds four optional top-level
fields. This keeps existing struct literals and handlers source-compatible.

`queries` is capped at 48 KiB and 25 rows per group. Its optional groups are:

| Group | Contents |
| --- | --- |
| `messages` | Channel, pin/search mode, query, loading/error, total/partial, opaque next cursor and bounded message ID/author/excerpt rows. |
| `archives` | Parent, public/private/joined-private kind, loading/error, thread summaries and opaque next cursor. |
| `members` | Channel/query, loading/error, bounded user/nickname/role rows and truncation. |
| `profile` | Requested user/server, loading/error and a bounded profile with bio, pronouns, nickname, roles and `limited`. |
| `gifs` | Optional query, loading/error, bounded HTTPS result metadata, categories and truncation. No GIF bytes enter Wasm. |

`messaging_settings` exposes only the loaded account preference snapshot. Each
guild-ID array exposes at most 1,024 of the native model's sorted IDs and sets
`truncated` when either list is longer. `guild_folders`
contains the complete loaded layout and service version, bounded to 1,000 folders,
1,000 unique server IDs and 128 KiB of native heap data. Missing fields mean the
capability was not granted, the native data is not loaded, or lower-priority
extended data was omitted to keep the complete invocation below its 256 KiB ABI
limit. Query results are retained ahead of settings and folder snapshots.

`action_result` has the plugin-supplied `request_id`, an `accepted`/`rejected`
status and a stable result code. It is present only for the matching app-event call
after a tracked action is applied. It describes native admission, not later network
completion.

This complete app-event handler reads the extended wrapper while remaining passive:

```rust
use monkado_extension_sdk::{AppOutput, ExtendedAppInvocation};

fn handle(input: ExtendedAppInvocation) -> AppOutput {
    if let Some(result) = input.action_result {
        // Save or display the stable request_id/status/code on a later foreground call.
        let _ = (result.request_id, result.status, result.code);
    }
    if let Some(profile) = input.queries.and_then(|queries| queries.profile) {
        let _ = (profile.user_id, profile.loading, profile.data);
    }
    AppOutput::default()
}

monkado_extension_sdk::export!(handle);
```

Declare the handler action with surface `app_event`. Request `app_events` plus only
the extended capabilities it reads. Event handlers cannot open panels or return
host effects.

Read app data through `AppInvocation.app`. The host copies only bounded,
already-loaded state. Reading a group does not fetch history, discover guild
members, join a call or issue a network request. Each group requires its own
capability. A group may still be absent after consent because its data is
unavailable, disconnected, inaccessible or not fresh enough.

### IDs, absence and partial data

Channel, guild, message and user IDs are decimal **strings**, such as `"100"`.
They represent nonzero `u64` values, use at most 20 bytes, and must not be treated
as ordinary JSON numbers: some languages lose precision for large numeric IDs.
Keep them as strings when comparing or returning them in a host proposal.

| Value | How to interpret it |
| --- | --- |
| Missing optional group, such as no `timeline` | No data was supplied. Do not infer that the channel has no messages. |
| `"items": []` or `"messages": []` | The group exists, but contains no eligible rows in this snapshot. Check `truncated` too. |
| `"truncated": true` | The list is known to be partial because of loading state, missing rows or host limits. |
| `"truncated": false` | The host did not mark this snapshot partial. It still is not a promise of a complete service-wide directory or history. |
| `"unread": null` | The read state is unknown; this differs from `false`. |
| `"content": ""` | Known empty text, which is valid for a message containing other content. |

The SDK maps an omitted optional field and explicit JSON `null` to `None`.
Most new optional fields are omitted by the host. `ReadSnapshot.unread` is the
exception: unknown unread state is serialized as `null`.

The complete app snapshot is at most 64 KiB serialized. The collector also has
budgets including item overhead: 10 KiB for channels (plus 48 KiB for the focus
server's channels, see [ChannelDirectorySnapshot](SDK-Channels-and-Guilds#channeldirectorysnapshot-loaded-channel-list)),
20 KiB for timeline, 6 KiB each for members, presence and channel-detail
recipients, and 8 KiB for guilds. If these groups together would pass the 64-KiB
cap, channel directory items are dropped from the end until the snapshot fits.
Message details and relationships have 8-KiB and 4-KiB group limits
and also consume the remaining shared 64-KiB snapshot budget. They can truncate
earlier when other groups are present. Channel metadata and member details each
have a 6-KiB group ceiling and share that remaining global budget too. Member
rows are trimmed first to fit; either new group may be omitted if insufficient
space remains. A list may reach its byte budget before
its item limit. These limits do not guarantee that every handler fits the sandbox's
fuel budget; parsing and your own processing also consume fuel.

### AppSnapshot: choose the group you need

For the examples below, `app` is a borrowed `AppSnapshot`. Each field is an
`Option<T>` in Rust and an object when present in JSON.

| Wire field | SDK Rust type | Required capability and availability | Reading it |
| --- | --- | --- | --- |
| `message_content` | [`Option<MessageContentSnapshot>`](SDK-Messages#messagecontentsnapshot-bounded-rich-message-summaries) | `message_content`; fresh readable selected timeline; rich summaries only, no media URLs or referenced text. | `app.message_content.as_ref()` |
| `forum_data` | [`Option<ForumDataSnapshot>`](SDK-Channels-and-Guilds#forumdatasnapshot-loaded-sibling-posts-and-threads) | `forum_data`; fresh readable selected guild text/forum/media parent or thread with an accessible readable parent. | `app.forum_data.as_ref()` |
| `conversation_activity` | [`Option<ConversationActivitySnapshot>`](SDK-Messages#conversationactivitysnapshot-loaded-pins-and-typing-indicators) | `conversation_activity`; fresh readable selected conversation; loaded pins and current typing IDs only. | `app.conversation_activity.as_ref()` |
| `channel_metadata` | [`Option<ChannelMetadataSnapshot>`](SDK-Channels-and-Guilds#channelmetadatasnapshot-loaded-channel-settings-threads-and-permissions) | `channel_metadata`; connected, fresh, viewable and readable selected guild channel; optional settings/post fields may remain unknown. | `app.channel_metadata.as_ref()` |
| `member_details` | [`Option<MemberDetailsSnapshot>`](SDK-Members-and-Roles#memberdetailssnapshot-loaded-guild-members-and-role-labels) | `member_details`; connected, fresh readable selected guild channel with a matching fresh loaded member pane. | `app.member_details.as_ref()` |
| `message_details` | [`Option<MessageDetailsSnapshot>`](SDK-Messages#messagedetailssnapshot-loaded-replies-mentions-attachments-and-reactions) | `message_details`; connected, fresh, readable selected timeline, without message text. | `app.message_details.as_ref()` |
| `relationships` | [`Option<RelationshipsSnapshot>`](SDK-Users-and-Relationships#relationshipssnapshot-loaded-account-relationships) | `relationships`; connected, already-loaded friend/request/restricted lists. | `app.relationships.as_ref()` |
| `account_profile` | [`Option<AccountProfileSnapshot>`](SDK-Users-and-Relationships#accountprofilesnapshot-the-current-accounts-loaded-profile) | `account_profile`; connected current account, with optional already-loaded own profile. | `app.account_profile.as_ref()` |
| `guilds` | [`Option<GuildDirectorySnapshot>`](SDK-Channels-and-Guilds#guilddirectorysnapshot-loaded-joined-servers) | `guild_directory`; connected, already-loaded joined servers. | `app.guilds.as_ref().map(\|group\| group.items.len())` |
| `channel_details` | [`Option<ChannelDetailsSnapshot>`](SDK-Channels-and-Guilds#channeldetailssnapshot-selected-channel-metadata-and-permissions) | `channel_details`; connected, accessible, fresh selected channel. | `app.channel_details.as_ref()` |
| `context` | [`Option<AppContextSnapshot>`](SDK-Users-and-Relationships#appcontextsnapshot-current-account-and-selected-chat) | `app_context`; current account and connection summary. Can remain available while disconnected. | `app.context.as_ref()` |
| `channels` | [`Option<ChannelDirectorySnapshot>`](SDK-Channels-and-Guilds#channeldirectorysnapshot-loaded-channel-list) | `channel_directory`; Gateway connected. Only loaded channels the user can view; a selected channel known to be unavailable is excluded. | `app.channels.as_ref().map(\|group\| group.items.len())` |
| `timeline` | [`Option<TimelineSnapshot>`](SDK-Messages#timelinesnapshot-and-messagesnapshot-loaded-messages) | `timeline`; selected text-capable conversation, connected, readable history and fresh timeline. | `app.timeline.as_ref()` |
| `members` | [`Option<MembersSnapshot>`](SDK-Members-and-Roles#memberssnapshot-loaded-people-in-this-conversation) | `members`; connected, accessible selected conversation with a fresh loaded member list, or loaded DM/group-DM recipients. | `app.members.as_ref()` |
| `presence` | [`Option<PresenceSnapshot>`](SDK-Members-and-Roles#presencesnapshot-and-presenceentry-known-status-only) | `presence`; the same selected member/recipient scope, using only known status entries. | `app.presence.as_ref()` |
| `voice` | [`Option<VoiceSnapshot>`](SDK-Voice-and-Read-State#voicesnapshot-the-current-call) | `voice_state`; current call summary, or an idle summary when there is no accessible active call. The call may be in a different channel from the selected chat. | `app.voice.as_ref()` |
| `read_state` | [`Option<ReadSnapshot>`](SDK-Voice-and-Read-State#readsnapshot-unread-and-mentions) | `read_state`; selected-channel summary. The group can exist with no channel and unknown unread state. | `app.read_state.as_ref()` |
| `settings` | [`Option<LocalSettingsSnapshot>`](SDK-Settings#localsettingssnapshot-reading-preferences) | `local_settings`; current local reading/layout preferences. | `app.settings.as_ref()` |
| `notification_settings` | [`Option<NotificationSettingsSnapshot>`](SDK-Settings#notificationsettingssnapshot-device-local-notifications) | `notification_settings`; device-local notification preferences, absent without the grant or on older hosts. | `app.notification_settings.as_ref()` |
| `audio_settings` | [`Option<AudioSettingsSnapshot>`](SDK-Settings#audiosettingssnapshot-device-audio) | `audio_settings`; local gain and effective input processing. Absent without the grant or on older hosts. | `app.audio_settings.as_ref()` |
| `own_presence` | [`Option<OwnPresenceSnapshot>`](SDK-Settings#ownpresencesnapshot-your-status-and-activity-preference) | `account_control`; your local status and activity-sharing preference. Absent without the grant or on older hosts. | `app.own_presence.as_ref()` |

On disconnect, the collector omits account profile, guilds, channel details,
channel directory, timeline, message details, relationships, channel metadata,
member details, message content, forum data, conversation activity, members and presence. It also removes the selected
channel from context and read state. The account label in context,
settings and independently available voice state may remain. A known inaccessible
channel is not exposed through the selected-channel groups. Active private
conversations remain eligible when the user has access and grants the relevant
read capability.

### Example: read a snapshot without confusing unknown with zero

Declare `show` as a `panel` action and request `app_context`, `timeline` and
`read_state`. This handler displays only bounded summaries. It does not save
conversation content, fetch anything or propose a host action. The event guard
also makes it safe if you later add an `app_event` action.

```rust
use monkado_extension_sdk::{AppInvocation, AppOutput, Element, Output};

fn handle(input: AppInvocation) -> AppOutput {
    if input.app_event.is_some() || input.message_event.is_some()
        || input.invocation.action != "show"
    {
        return AppOutput::default();
    }
    let text = match input.app.as_ref() {
        None => "App data is unavailable.".into(),
        Some(app) => {
            let channel = app.context.as_ref()
                .and_then(|context| context.channel.as_ref())
                .map_or("No accessible chat selected", |channel| channel.name.as_str());
            let messages = match app.timeline.as_ref() {
                Some(timeline) => format!("{} loaded messages{}",
                    timeline.messages.len(),
                    if timeline.truncated { " (partial)" } else { "" }),
                None => "Timeline unavailable".into(),
            };
            let unread = match app.read_state.as_ref().and_then(|read| read.unread) {
                Some(true) => "Unread",
                Some(false) => "Read",
                None => "Read state unknown",
            };
            format!("{channel}\n{messages}\n{unread}")
        }
    };
    AppOutput {
        output: Output { panel: vec![Element::Text { text }], ..Default::default() },
        ..Default::default()
    }
}

monkado_extension_sdk::export!(handle);
```

## Legacy object links

<a id="appcontextsnapshot-current-account-and-selected-chat"></a>
- [AppContextSnapshot: current account and selected chat](SDK-Users-and-Relationships#appcontextsnapshot-current-account-and-selected-chat)

<a id="usersnapshot-and-channelsnapshot-shared-identity-objects"></a>
- [UserSnapshot and ChannelSnapshot: shared identity objects](SDK-Users-and-Relationships#usersnapshot-and-channelsnapshot-shared-identity-objects)

<a id="accountprofilesnapshot-the-current-accounts-loaded-profile"></a>
- [AccountProfileSnapshot: the current account's loaded profile](SDK-Users-and-Relationships#accountprofilesnapshot-the-current-accounts-loaded-profile)

<a id="relationshipssnapshot-loaded-account-relationships"></a>
- [RelationshipsSnapshot: loaded account relationships](SDK-Users-and-Relationships#relationshipssnapshot-loaded-account-relationships)

<a id="guilddirectorysnapshot-loaded-joined-servers"></a>
- [GuildDirectorySnapshot: loaded joined servers](SDK-Channels-and-Guilds#guilddirectorysnapshot-loaded-joined-servers)

<a id="channeldetailssnapshot-selected-channel-metadata-and-permissions"></a>
- [ChannelDetailsSnapshot: selected-channel metadata and permissions](SDK-Channels-and-Guilds#channeldetailssnapshot-selected-channel-metadata-and-permissions)

<a id="channelmetadatasnapshot-loaded-channel-settings-threads-and-permissions"></a>
- [ChannelMetadataSnapshot: loaded channel settings, threads and permissions](SDK-Channels-and-Guilds#channelmetadatasnapshot-loaded-channel-settings-threads-and-permissions)

<a id="channeldirectorysnapshot-loaded-channel-list"></a>
- [ChannelDirectorySnapshot: loaded channel list](SDK-Channels-and-Guilds#channeldirectorysnapshot-loaded-channel-list)

<a id="forumdatasnapshot-loaded-sibling-posts-and-threads"></a>
- [ForumDataSnapshot: loaded sibling posts and threads](SDK-Channels-and-Guilds#forumdatasnapshot-loaded-sibling-posts-and-threads)

<a id="timelinesnapshot-and-messagesnapshot-loaded-messages"></a>
- [TimelineSnapshot and MessageSnapshot: loaded messages](SDK-Messages#timelinesnapshot-and-messagesnapshot-loaded-messages)

<a id="messagecontentsnapshot-bounded-rich-message-summaries"></a>
- [MessageContentSnapshot: bounded rich-message summaries](SDK-Messages#messagecontentsnapshot-bounded-rich-message-summaries)

<a id="conversationactivitysnapshot-loaded-pins-and-typing-indicators"></a>
- [ConversationActivitySnapshot: loaded pins and typing indicators](SDK-Messages#conversationactivitysnapshot-loaded-pins-and-typing-indicators)

<a id="messagedetailssnapshot-loaded-replies-mentions-attachments-and-reactions"></a>
- [MessageDetailsSnapshot: loaded replies, mentions, attachments and reactions](SDK-Messages#messagedetailssnapshot-loaded-replies-mentions-attachments-and-reactions)

<a id="memberdetailssnapshot-loaded-guild-members-and-role-labels"></a>
- [MemberDetailsSnapshot: loaded guild members and role labels](SDK-Members-and-Roles#memberdetailssnapshot-loaded-guild-members-and-role-labels)

<a id="memberssnapshot-loaded-people-in-this-conversation"></a>
- [MembersSnapshot: loaded people in this conversation](SDK-Members-and-Roles#memberssnapshot-loaded-people-in-this-conversation)

<a id="presencesnapshot-and-presenceentry-known-status-only"></a>
- [PresenceSnapshot and PresenceEntry: known status only](SDK-Members-and-Roles#presencesnapshot-and-presenceentry-known-status-only)

<a id="voicesnapshot-the-current-call"></a>
- [VoiceSnapshot: the current call](SDK-Voice-and-Read-State#voicesnapshot-the-current-call)

<a id="readsnapshot-unread-and-mentions"></a>
- [ReadSnapshot: unread and mentions](SDK-Voice-and-Read-State#readsnapshot-unread-and-mentions)

<a id="localsettingssnapshot-reading-preferences"></a>
- [LocalSettingsSnapshot: reading preferences](SDK-Settings#localsettingssnapshot-reading-preferences)

<a id="notificationsettingssnapshot-device-local-notifications"></a>
- [NotificationSettingsSnapshot: device-local notifications](SDK-Settings#notificationsettingssnapshot-device-local-notifications)

<a id="audiosettingssnapshot-device-audio"></a>
- [AudioSettingsSnapshot: device audio](SDK-Settings#audiosettingssnapshot-device-audio)

<a id="ownpresencesnapshot-your-status-and-activity-preference"></a>
- [OwnPresenceSnapshot: your status and activity preference](SDK-Settings#ownpresencesnapshot-your-status-and-activity-preference)

<a id="localsettingssnapshot-five-reading-preferences"></a>

See [Reading preferences](SDK-Settings#localsettingssnapshot-reading-preferences).
