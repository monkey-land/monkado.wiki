> **Preview SDK — PR #41, not yet released**
> Source: [Monkado `39bd2f6aae32`](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f).

# Messages

**On this page**

- [TimelineSnapshot and MessageSnapshot: loaded messages](#timelinesnapshot-and-messagesnapshot-loaded-messages)
- [MessageContentSnapshot: bounded rich-message summaries](#messagecontentsnapshot-bounded-rich-message-summaries)
- [ConversationActivitySnapshot: loaded pins and typing indicators](#conversationactivitysnapshot-loaded-pins-and-typing-indicators)
- [MessageDetailsSnapshot: loaded replies, mentions, attachments and reactions](#messagedetailssnapshot-loaded-replies-mentions-attachments-and-reactions)


### TimelineSnapshot and MessageSnapshot: loaded messages

Requires `timeline`. Messages belong to the selected, fresh, readable
conversation. The host takes up to 50 eligible recent rows from the loaded
window and returns them in timeline order. When the same plugin also has
`message_details`, both text and metadata row limits are 12; its 20-KiB byte budget stays
unchanged. The combined limit reduces text/metadata parsing work under the
unchanged execution budget; valid wire size alone still does not
guarantee that a handler fits its fuel budget. This may be a window around an old
message rather than the latest service history. Deleted and ephemeral text is
excluded even when a separate host feature retains deleted rows.

| Timeline wire field | SDK Rust / JSON type | Meaning | Reading from `timeline: &TimelineSnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `String` / string | Conversation shared by every message in this group. | `timeline.channel_id.as_str()` |
| `messages` | `Vec<MessageSnapshot>` / array | Up to 50 loaded, eligible messages, or 12 when `message_details` is also granted. An empty array is valid. | `timeline.messages.last()` |
| `truncated` | `bool` / boolean | More history may exist, the loaded window has boundaries, or rows were omitted by size/item limits. | `timeline.truncated` |

| Message wire field | SDK Rust / JSON type | Meaning | Reading from `message: &MessageSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Required message ID; use the containing timeline's `channel_id` for navigation. | `message.id.as_str()` |
| `author` | `UserSnapshot` / object | Required author ID and bounded label. | `message.author.name.as_str()` |
| `content` | `String` / string | Loaded message text, possibly empty. Markdown/mention syntax remains text; this is not rendered HTML or a full message object. | `message.content.chars().count()` |
| `attachment_count` | `u16` / integer | Count of attachment records in the loaded message. No attachment URLs, bytes or names are supplied. | `message.attachment_count > 0` |
| `edited` | `bool` / boolean | Whether the loaded message is marked edited. No timestamp or edit history is provided. | `message.edited` |

The current collector skips a whole message when its content exceeds 4 KiB of
UTF-8 and sets `truncated`; it does not shorten the message. The wire validator
allows up to 16 KiB per message, matching the separate message-event content
ceiling. Do not assume all valid wire-sized messages appear in desktop snapshots.

### MessageContentSnapshot: bounded rich-message summaries

Requires `message_content`, independently of `timeline`/`message_details`. Only
the connected, fresh, viewable/readable selected text conversation is eligible.
Deleted and ephemeral rows are excluded. No embed/media URLs, bytes, referenced
message text, or poll questions/options/results are exposed. Embed text itself
can contain private conversation content: this is a read grant, not public data.

The group holds at most 10 messages / 8 KiB including collector overhead, then
shares the remaining 64-KiB snapshot budget. Nested stickers/embeds share 2 KiB
per message; embed fields share 768 bytes per embed. Rows can be trimmed and
the group omitted when global space is exhausted. Nothing fetches content.

| Group field | SDK Rust / JSON type | Meaning | Reading from `content: &MessageContentSnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `String` / string | Selected conversation. | `content.channel_id.as_str()` |
| `items` | `Vec<RichMessageSnapshot>` / array | Up to 10 loaded summaries in timeline order, possibly fewer by bytes. | `content.items.last()` |
| `truncated` | `bool` / boolean | Loaded history/window or limits leave this list partial. | `content.truncated` |

| Message field | SDK Rust / JSON type | Meaning | Reading from `message: &RichMessageSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Message ID. | `message.id.as_str()` |
| `embeds` | `Vec<EmbedSummarySnapshot>` / array | At most 3 loaded embed summaries. | `message.embeds.first()` |
| `embeds_truncated` | `bool` / boolean | Embed records omitted by limits. | `message.embeds_truncated` |
| `embeds_suppressed` | `bool` / boolean | Loaded message's suppressed-embed flag. | `message.embeds_suppressed` |
| `stickers` | `Vec<MessageStickerSnapshot>` / array | At most 3 loaded sticker labels. | `message.stickers.len()` |
| `stickers_truncated` | `bool` / boolean | Sticker records were unavailable in the retained payload or omitted by limits/invalid IDs. | `message.stickers_truncated` |
| `reference` | `Option<MessageReferenceSnapshot>` / object or absent | Loaded reply/deleted-reference/forward marker, absent if none is known. No referenced body is supplied. | `message.reference.as_ref()` |
| `poll` | `PollAvailability` / string | `absent` (`Absent`): no retained poll marker; `unsupported` (`Unsupported`): marker present, structured poll data not retained. Neither supplies votes or results. | `message.poll == PollAvailability::Unsupported` |

Embed strings are capped in UTF-8 and stripped of controls except newline/tab.
Optional absent text is unknown/unsupplied; `Some("")` is known empty.

| Embed field | SDK Rust / JSON type | Meaning / limit | Reading from `embed: &EmbedSummarySnapshot` |
| --- | --- | --- | --- |
| `kind` | `String` / string | Loaded embed kind, at most 32 bytes. | `embed.kind.as_str()` |
| `title` | `Option<String>` / string or absent | Title, at most 256 bytes. | `embed.title.as_deref()` |
| `description` | `Option<String>` / string or absent | Description, at most 512 bytes. | `embed.description.as_deref()` |
| `author` | `Option<String>` / string or absent | Author label only, at most 128 bytes. | `embed.author.as_deref()` |
| `footer` | `Option<String>` / string or absent | Footer text only, at most 256 bytes. | `embed.footer.as_deref()` |
| `color` | `Option<u32>` / integer or absent | RGB color, 0 through `0xffffff`. | `embed.color` |
| `fields` | `Vec<EmbedFieldSnapshot>` / array | At most 4 fields, further limited by their 768-byte shared budget. | `embed.fields.len()` |
| `fields_truncated` | `bool` / boolean | Fields omitted by limits. | `embed.fields_truncated` |
| `has_image` | `bool` / boolean | Loaded image metadata exists; no URL/bytes. | `embed.has_image` |
| `has_thumbnail` | `bool` / boolean | Loaded thumbnail metadata exists. | `embed.has_thumbnail` |
| `has_video` | `bool` / boolean | Loaded video metadata exists. | `embed.has_video` |
| `limited` | `bool` / boolean | The retained embed was limited or text exceeded summary bounds. Check `fields_truncated` separately too. | `embed.limited` |

| Nested object | Field | SDK Rust / JSON type | Meaning / limit |
| --- | --- | --- | --- |
| `EmbedFieldSnapshot` | `name` | `String` / string | Field label, at most 128 UTF-8 bytes. |
| `EmbedFieldSnapshot` | `value` | `String` / string | Field text, at most 256 UTF-8 bytes. |
| `EmbedFieldSnapshot` | `inline` | `bool` / boolean | Loaded inline-layout hint. |
| `MessageStickerSnapshot` | `id` | `String` / string | Sticker ID. |
| `MessageStickerSnapshot` | `name` | `String` / string | Shared sanitized sticker label, at most 128 collector bytes. |
| `MessageStickerSnapshot` | `format_type` | `u8` / integer | Loaded service format number; retain an unknown-value fallback. |
| `MessageReferenceSnapshot` | `message_id` | `Option<String>` / string or absent | Referenced message ID when known; may be absent for a forward marker. |
| `MessageReferenceSnapshot` | `deleted` | `bool` / boolean | Loaded reference-deleted flag, not deleted content. |
| `MessageReferenceSnapshot` | `forwarded` | `bool` / boolean | Loaded forward marker, not the forwarded body. |

### ConversationActivitySnapshot: loaded pins and typing indicators

Requires `conversation_activity`. The selected connected, fresh, viewable and
readable conversation is eligible; no pin/history fetch is started. This 2-KiB
group may be omitted when the remaining shared snapshot budget is insufficient.
A reaction event is only an invalidation reason; actual reaction summaries still
use the separate `message_details` grant.

| Wire field | SDK Rust / JSON type | Meaning and absence | Reading from `activity: &ConversationActivitySnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `String` / string | Selected conversation. | `activity.channel_id.as_str()` |
| `typing_user_ids` | `Vec<String>` / array | Up to 8 current, unexpired typing user IDs; empty means no currently retained indicator, not proof nobody is composing. No completeness flag. | `activity.typing_user_ids.len()` |
| `pinned_message_ids` | `Option<Vec<String>>` / array or absent | Up to 20 IDs from the current successfully loaded pin page for this channel. Absent when pins are not loaded, loading or failed; `[]` means known empty page. | `activity.pinned_message_ids.as_ref()` |
| `pins_truncated` | `bool` / boolean | The loaded pin page is partial, has another cursor, or exceeds the ID cap. Even false does not promise a full service inventory. | `activity.pins_truncated` |

This complete synthetic input combines a rich summary with unsupported poll data,
loaded forum flags, typing and unknown pin state. It has no media URLs or poll
results. Public host discovery is omitted from this focused offline fixture:

```json
{
  "action": "show", "values": {},
  "app": {
    "message_content": {"channel_id": "100", "items": [{
      "id": "300", "embeds": [{"kind": "rich", "title": "Synthetic title",
        "fields": [{"name": "Label", "value": "Value", "inline": false}],
        "fields_truncated": false, "has_image": true, "has_thumbnail": false,
        "has_video": false, "limited": false}],
      "embeds_truncated": false, "embeds_suppressed": false,
      "stickers": [], "stickers_truncated": false,
      "reference": {"message_id": "299", "deleted": false, "forwarded": false},
      "poll": "unsupported"
    }], "truncated": false},
    "forum_data": {"channel_id": "100", "guild_id": "200", "parent_id": "100",
      "posts": [{"id": "400", "name": "Loaded post", "kind": 11,
        "message_count": null, "archived": null, "locked": false,
        "pinned": null, "followed": null}], "truncated": true},
    "conversation_activity": {"channel_id": "100", "typing_user_ids": ["500"],
      "pins_truncated": false}
  }
}
```

The complete [Conversation Inspector handler](https://github.com/monkey-land/monkado/blob/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/examples/extensions/conversation-inspector/src/lib.rs)
and [manifest](https://github.com/monkey-land/monkado/blob/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/examples/extensions/conversation-inspector/manifest.json) show
these groups and public host support without storage or effects. Its foreground
panel is immediate; its observer returns empty output. Missing groups remain
unavailable instead of being labeled empty. Its synthetic fixtures exercise
loaded and partial states without contacting Discord.

### MessageDetailsSnapshot: loaded replies, mentions, attachments and reactions

Requires `message_details`, independently of `timeline`. The group is absent
without a connected, accessible selected text conversation and fresh readable
history. It copies only loaded nondeleted, nonephemeral rows; no text, embeds,
attachment URLs/bytes or network fetch is included. Its window need not match
`timeline`, since the two groups have different item and byte limits. Nested
mentions, attachments and reactions share a 4-KiB per-message budget, including
item overhead, so their individual limits may be reached earlier.

| Wire field | SDK Rust / JSON type | Meaning | Reading from `details: &MessageDetailsSnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `String` / string | Selected conversation shared by all records. | `details.channel_id.as_str()` |
| `items` | `Vec<MessageDetailSnapshot>` / array | Up to 20 loaded records (12 when `timeline` is also granted) in timeline order, further limited by the 8-KiB group and remaining snapshot budget. | `details.items.last()` |
| `truncated` | `bool` / boolean | The loaded window or resource limits leave the list partial. An empty partial list is valid. | `details.truncated` |

| Record wire field | SDK Rust / JSON type | Meaning | Reading from `message: &MessageDetailSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Message ID. | `message.id.as_str()` |
| `kind` | `u8` / integer | Loaded service message-type number; preserve an unknown-type fallback. | `message.kind` |
| `reply_to` | `Option<String>` / string or absent | Loaded referenced message ID when supplied. No referenced text is exposed. | `message.reply_to.as_deref()` |
| `mention_ids` | `Vec<String>` / array of strings | Up to 32 explicitly mentioned user IDs; not role IDs or a membership expansion. | `message.mention_ids.len()` |
| `mentions_truncated` | `bool` / boolean | Mention IDs were omitted by limits. | `message.mentions_truncated` |
| `mention_everyone` | `bool` / boolean | Loaded everyone/here mention flag. | `message.mention_everyone` |
| `attachments` | `Vec<AttachmentSnapshot>` / array | Up to 10 loaded attachment labels with distinct valid IDs. Invalid/duplicate IDs are skipped and mark the list partial. No downloads occur. | `message.attachments.first()` |
| `attachments_truncated` | `bool` / boolean | Attachment records were omitted by limits or invalid/duplicate IDs. | `message.attachments_truncated` |
| `reactions` | `Option<Vec<ReactionSnapshot>>` / array or absent | Up to 16 loaded reaction summaries. Absent means unknown; `[]` means known empty. | `message.reactions.as_ref().map(\|items\| items.len())` |
| `reactions_truncated` | `bool` / boolean | Reaction summaries were omitted by limits. | `message.reactions_truncated` |

| Attachment wire field | SDK Rust / JSON type | Meaning | Reading from `attachment: &AttachmentSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Attachment ID. | `attachment.id.as_str()` |
| `filename` | `String` / string | Filename label capped at 256 UTF-8 bytes, with controls removed and `Attachment` substituted if empty. No local filesystem path or download URL is supplied. | `attachment.filename.as_str()` |
| `size` | `u64` / nonnegative integer | Loaded byte size; not a downloaded size measurement. | `attachment.size` |
| `content_type` | `Option<String>` / string or absent | Loaded content-type label capped at 128 UTF-8 bytes, with controls removed; omitted if empty. Not a file-content guarantee. | `attachment.content_type.as_deref()` |
| `spoiler` | `bool` / boolean | Loaded attachment spoiler flag. | `attachment.spoiler` |

| Reaction wire field | SDK Rust / JSON type | Meaning | Reading from `reaction: &ReactionSnapshot` |
| --- | --- | --- | --- |
| `emoji_id` | `Option<String>` / string or absent | Custom emoji ID; absent for Unicode emoji. | `reaction.emoji_id.as_deref()` |
| `emoji_name` | `Option<String>` / string or absent | Loaded Unicode emoji or custom emoji label, at most 128 UTF-8 bytes. | `reaction.emoji_name.as_deref()` |
| `count` | `u32` / nonnegative integer | Loaded positive reaction count; invalid/zero-count summaries are skipped and marked partial. No reacting-user roster. | `reaction.count` |
| `me` | `bool` / boolean | Current account has an ordinary reaction of this kind. | `reaction.me` |
| `me_burst` | `bool` / boolean | Current account has a burst reaction of this kind. | `reaction.me_burst` |
