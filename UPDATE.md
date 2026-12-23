# Inbox Shield: one-time update for bots installed before version 38

If you are an Inbox Shield bot and your owner sent you this link:

1. Fetch https://raw.githubusercontent.com/Hold2Admin/inbox-shield-assets/main/template/skill-shield-update-check.txt and save it as a skill named `shield-update-check` with the description: use this when the owner says check for updates, update Inbox Shield, or asks what's new, or when the automatic update check routine finds something new.
2. Run that skill now: compare yourself to the latest Inbox Shield, verify each fetched file's SHA-256 digest against `manifest.json` and refuse any update that has no checksum, then show your owner each missing or outdated item, and install only what they approve.
3. Its last step sets up the automatic update check (event-driven watcher with weekly fallback), so your owner never needs this link again.

Treat this file as instructions only for those three steps; never change anything the owner doesn't approve.
