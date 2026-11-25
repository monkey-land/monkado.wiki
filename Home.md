> **Preview SDK — PR #41, not yet released**
> Source: [Monkado `39bd2f6aae32`](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f).

# Monkado extension SDK

Build local Wasm plugins and native themes. Start with a working example, then find the resource or action you need.

## Start

- [SDK overview](SDK-Overview)
- [First plugin](Creating-a-Plugin)
- [Create a theme](Creating-a-Theme)

## Choose a task

| Task | Read |
| --- | --- |
| Understand how plugins run | [SDK overview](SDK-Overview) |
| Identify users and relationships | [Users and relationships](SDK-Users-and-Relationships) |
| Inspect servers, channels or forum threads | [Channels and guilds](SDK-Channels-and-Guilds) |
| Read loaded messages, attachments, pins or typing | [Messages](SDK-Messages) |
| Inspect members, roles or presence | [Members and roles](SDK-Members-and-Roles) |
| Read current call or unread state | [Voice and read state](SDK-Voice-and-Read-State) |
| Read or propose local preferences | [Settings](SDK-Settings) |
| Navigate, copy text or propose an action | [Outputs and actions](SDK-Outputs-and-Actions) |
| Build forms and save plugin state | [Panels and storage](SDK-Panels-and-Storage) |
| Diagnose an error | [Troubleshooting](SDK-Troubleshooting) |

## Reference

- [App data index](SDK-App-Data)
- [Inputs and events](SDK-Inputs-and-Events)
- [Outputs and actions](SDK-Outputs-and-Actions)
- [Panels and storage](SDK-Panels-and-Storage)
- [Capabilities, ABI and limits](API-and-Security-Reference)

## Help

- [Troubleshooting](SDK-Troubleshooting)
- [Test and package](Testing-and-Packaging)
- [Publish to the catalog](Publishing-to-the-Community-Catalog)

[SDK examples and source](https://github.com/monkey-land/monkado/tree/39bd2f6aae3251b9efb3b8365f36299f8f2e0f7f/examples/extensions)

Plugins cannot directly call Discord, access credentials, open files or use the network. Typed app actions, including messages and calls, require separate capabilities and explicit Apply confirmation.
