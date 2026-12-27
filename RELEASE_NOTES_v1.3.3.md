# Role Weaver v1.3.3

This release improves server and character selection, character development
evidence, and the draft layout on Windows, Linux, and macOS.

## Changes

- Area changes no longer become new server profiles. A new connection or log
  session can identify a different server; uncertain character detection no
  longer guesses from another player's chat.
- Character development proposals consider all in-character chat recorded in
  the game log, including lines typed manually. Other players' replies provide
  context, while proposed changes require evidence from your character's own
  words or actions. Approval remains entirely up to the player.
- The new **Translation Mode** checkbox is on by default. Turn it off for a
  single editable draft in the game language; turn it on for the familiar
  Translation window and two editable language drafts.

## Updating

**Back up your Role Weaver data before updating**, then stop the current game
session. Existing users can open **Updates**, choose **Check for Updates**, and
download the verified release. Installed Windows copies can run the new Setup
installer. Windows portable and Linux copies prepare a new folder with copied
saved data, leaving the old folder available for rollback. Linux users then run
`bash install-linux.sh` in the new folder. On macOS, use the separate
[macOS v1.3.3 release](https://github.com/RoleWeaver/roleweaver/releases/tag/mac-v1.3.3)
for Apple Silicon or Intel.

See [Updates](UPDATES.md), the [player guide](PLAYER_GUIDE.md), and
[acceptance checks](TESTING_v1.3.3.md).
