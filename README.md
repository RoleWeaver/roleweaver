# Role Weaver

Role Weaver supports all editions of Neverwinter Nights (NWN) and Neverwinter Nights 2 (NWN2), including Original NWN, Diamond, both Enhanced Editions, and NWN2 with Client Extender. Available input features depend on the platform; see [game setup](GAME_VERSIONS.md).

**AI-assisted persistent character and campaign continuity for Neverwinter Nights and Neverwinter Nights 2 — for players and Dungeon Masters.**

Role Weaver watches the NWN client log, builds roleplay context, and helps generate character-consistent dialogue and emotes. It combines editable AI-assisted replies with persistent character memory, continuity, relationships, character development, NPC briefings, and DM campaign-management tools.

> **The human owns the character; Role Weaver helps preserve the story.**

## Multiplayer Server Notice

Multiplayer servers have different policies on AI-assisted tools and generated content. **Always check and follow server rules before using Role Weaver**, particularly its text-generation features.

Role Weaver also provides character memory, relationship tracking, profiles, and other features that remain useful without generated dialogue, but still ensure to follow server policies.

## Version 1.3.3

Keeps server identity stable across area changes, broadens the in-character
evidence used for player-approved character development, and adds a Translation
Mode checkbox for either two language drafts or one game-language draft.
[Download v1.3.3](https://github.com/RoleWeaver/roleweaver/releases/tag/v1.3.3).
Read [release notes](RELEASE_NOTES_v1.3.3.md) and [NWN2 logging](NWN2_LOGGING.md).

- Windows source and launchers are at the repository root.
- Linux source and launchers are in [linux/](linux/README.md), preserving X11 and Ubuntu Wayland support.
- [Backup and crash recovery](BACKUP_RECOVERY.md): atomic saves, rotating backups, startup recovery and safe restoration.
- [Edit and summary recovery](EDIT_SUMMARY_RECOVERY.md): autosaving Guidance, Character, Lore and AI Draft text; resuming pending summary batches without applying them twice.
- [Guardrails and AI usage](GUARDRAILS_AND_USAGE.md): local input/output checks plus request, token and estimated-cost monitoring.
- [Translation service](TRANSLATION.md): shared language contracts, protected terms and batch guarantees.
- [Updates](UPDATES.md): in-app stable-release checks, verified downloads, and platform-specific install steps.
- [Client fixes and acceptance checks](FEEDBACK_FIXES.md): quieter backups, Auto log selection, copy/clear recovery controls and Exit Program.

## Download for Windows

Use the latest release on the Role Weaver GitHub Releases page. For most users,
download **`RoleWeaver-Setup-v1.3.3.exe`**. A portable build,
**`RoleWeaver-Portable-v1.3.3.zip`**, is also provided.

Python is not required for either packaged Windows build. Early unsigned releases may trigger Microsoft SmartScreen.

## First-time setup

1. Install Role Weaver or extract the entire portable ZIP.
2. Launch Role Weaver.
3. Choose **Google Gemini**, **OpenAI**, or **LM Studio**.
4. For Gemini or OpenAI, create your own API key using the instructions below and paste it into Role Weaver.
5. Press **Test AI Connection**.
6. Create or select a character profile.
7. Select **Game Version**, then **Server / Log**. For NWN2, follow [logging setup](NWN2_LOGGING.md) and Browse to the client log receiving new chat.
8. Role Weaver discovers a local world profile and log format when possible.
9. Press **Start**, enter NWN, and roleplay.

### Google Gemini API key

1. Open **Google AI Studio** and sign in.
2. Open the **API Keys** page.
3. Choose **Create API key** if you do not already have one.
4. Copy the newly created key.
5. In Role Weaver, select **Google Gemini** as the provider.
6. Paste the key into the API Key field.
7. Press **Test AI Connection**.

New Gemini keys created in AI Studio use Google's current authorization-key system. Never post or share the key.

Official Gemini setup: https://ai.google.dev/gemini-api/docs/get-started

### OpenAI API key

1. Sign in to the **OpenAI API Platform**.
2. Open the API-key area and create a new secret API key.
3. Copy the key when it is shown and store it securely.
4. Make sure your API account has billing/credits configured if required for the model you choose. ChatGPT subscriptions and API billing are separate.
5. In Role Weaver, select **OpenAI** as the provider.
6. Paste the key into the API Key field.
7. Select an available model and press **Test AI Connection**.

Official OpenAI quickstart: https://platform.openai.com/docs/quickstart

For more detail, including LM Studio, see **AI_PROVIDER_SETUP.md**.

## Highlights

### Players
- Character-consistent dialogue and emotes from recent NWN conversation.
- F8 multiple candidate replies and F9 single-reply generation with editable user- and game-language drafts.
- Persistent character memory, relationships, emotional continuity, knowledge and story threads.
- Learned voice based on IC dialogue actually sent through NWN.
- Correction learning and player-approved Character Development.
- Guidance for steering a scene without rewriting the character profile.
- Manual or continuous incoming chat translation with protected setting names.
- Visible AI Context so you can inspect what roleplay material was supplied.

### Dungeon Masters
- Persistent NPC profiles and memories that can survive handoff between DMs.
- NPC Briefings covering current state, relationships, knowledge, commitments and recent continuity.
- Campaign Briefings for quickly returning to an ongoing campaign.
- Campaign Manager with description, current situation, storyline/story beats, objectives, important locations, player/party DM notes and session log.
- DM-only campaign notes kept out of character-generation context.
- Tracking of important information an NPC has previously shared with particular players.

## Main controls

| Control | Purpose |
| --- | --- |
| **F8** | Generate multiple candidate drafts in Role Weaver |
| **F9** | Generate one reply and translate it into the game language for review |
| **F10** | Toggle AFK (away from keyboard) |
| **F6** | Pause/resume listening |
| **F11** | Clear current conversation context |
| **F12** | Stop Role Weaver |

Both draft stages remain editable. Use **Translate Draft** after editing the
user-language version, review the game-language result, then paste it into NWN.

## Automatic world and log detection

Role Weaver does not ship with a named persistent-world compatibility list. It
discovers worlds from the NWN client logs already present on the user's computer
and stores those profiles locally.

The parser also adapts to several NWN chat-log layouts. When both `[CHAT WINDOW TEXT]` and a structured copy of the same message are present, Role Weaver prefers the structured record to avoid duplicate conversation context. Use **Rescan Logs** to refresh locally discovered worlds. **Browse...** can point Role Weaver at a different NWN client log; if the log identifies a world, that world is then added to the list.

See **AUTOMATIC_LOG_DETECTION.md** for the automatic detection and adaptive-parser details.

## Documentation

- **FIRST_RUN.md** — first-run setup
- **AI_PROVIDER_SETUP.md** — Gemini, OpenAI and LM Studio setup
- **PLAYER_GUIDE.md** — player workflow
- **DM_GUIDE.md** — NPC continuity and campaign tools
- **CHARACTER_PROFILE_GUIDE.md** — character profiles
- **INSTALLATION.md** — source installation
- **BUILDING_WINDOWS.md** — Windows builds and releases
- **DEVELOPMENT.md** — editable setup, tests and development packages
- **DEVELOPER_PACKAGE.md** — which download to use and where to change code
- **CONTRIBUTING.md** — pull-request and privacy expectations
- **ARCHITECTURE.md** — package boundaries and contributor-oriented design
- **GUARDRAILS_AND_USAGE.md** — guardrail settings, usage charts and local telemetry
- **TRANSLATION.md** — translation contracts and desktop workflow
- **UPDATES.md** — update checks, verified downloads and fresh-folder upgrades

## Development package

Shared services and a desktop update widget live in the installable
`src/roleweaver` package.
Every release workflow builds a Python wheel, source distribution and complete
developer-source ZIP in addition to end-user packages. Start with
`DEVELOPER_PACKAGE.md`, then `DEVELOPMENT.md`. The wheel does not contain the
desktop launchers; use a Git clone or developer ZIP to work on the full client.
Contributions should put shared behavior in the package instead of duplicating
it between the Windows and Linux entry points.

## Privacy and API keys

Role Weaver reads the NWN client log you configure. When using a hosted provider, relevant roleplay context is sent to that provider to generate a response. LM Studio can instead use a locally hosted model.

The local usage database stores request metadata and token counts, not prompts,
replies, Tells, translations or API keys. See **GUARDRAILS_AND_USAGE.md**.

**Never commit, upload, screenshot, or send your Gemini/OpenAI API key to anyone.** Role Weaver does not ship with API keys. If a key is exposed, revoke it with the provider and create a new one.

## Feedback and support

Contact **roleweaverinfo@gmail.com** with questions, bug reports, testing results, or suggestions. GitHub Issues are also welcome.

## License and disclaimer

Role Weaver is released under the MIT License. It is an independent community project and is not affiliated with or endorsed by Beamdog, BioWare, Wizards of the Coast, OpenAI, Google, or the operators of persistent-world servers. Neverwinter Nights and related names and trademarks belong to their respective owners.
# Backup and recovery

Automatic crash protection now creates rotating backups every five minutes and offers recovery after an unexpected shutdown. Manual backups remain under **Settings > Backup**. See [Backup and recovery](BACKUP_RECOVERY.md) for update instructions and coverage.

### AFK mode (v1.2.3)

F10 now toggles AFK. See [AFK mode](AFK_MODE.md) for 30-second attention checks, the three-minute cooldown, and platform support.

### Game selection (v1.2.3)

Use **Game Version** above **Server / Log** to select NWN:EE, Original NWN, Diamond, NWN2, NWN2 EE, or NWN2 with Client Extender. See [game setup and testing](GAME_VERSIONS.md) for log locations and compatibility limits.
