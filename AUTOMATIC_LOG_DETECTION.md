# Automatic World and Log Detection

Role Weaver does **not** ship with a named persistent-world server list.

Instead, it discovers worlds locally from the Neverwinter Nights client logs on the user's own computer. This keeps Role Weaver server-neutral while still isolating character profiles, lore, campaigns, rules, and memory by world.

## How detection works

Role Weaver scans likely NWN client logs and looks for generic signals such as:

- explicit `Connecting to server: ...` and `Welcome to ...` login text;
- early onboarding greetings that identify a world;
- the structure of chat records written by NWN.

Area-entry messages are used for current-area context, never as world identity. If
the log does not identify the world, Role Weaver uses a stable provisional ID
based on the local log path. This keeps area changes from splitting a character's
memory into separate world profiles. A new connection or a new log session with
a different explicit welcome can establish a new world. When identity remains
uncertain, select the desired local server profile manually.

## Adaptive log parsing

Role Weaver no longer chooses a parser from a named-server profile. It detects the dominant log representation and stores that information with the local world profile.

Recognized chat layouts include:

```text
[account-id] Character Name: [Talk] Message
Character Name: [Whisper] Message
[Talk] Character Name: Message
Character Name [Party]: Message
[CHAT WINDOW TEXT] [timestamp] Character Name: [Tell] Message
```

When NWN writes both a human-readable `[CHAT WINDOW TEXT]` copy and a structured copy of the same message, Role Weaver prefers the structured record so the conversation is not duplicated.

Supported channels are Talk, Whisper, Party, Tell, Shout, and DM.

## Local profiles

Detected worlds are saved in `settings.json` under `discovered_servers`. A local profile stores only information needed by Role Weaver, such as:

- display name;
- log-file path;
- detected parser format;
- last-seen timestamp.

Role Weaver does not contact a persistent-world server to perform detection and does not download a public compatibility list.

## Manual fallback

If automatic detection cannot identify a useful world or log format, use **Browse...** to choose the desired NWN log file directly. The adaptive parser remains available for unrecognized layouts.
