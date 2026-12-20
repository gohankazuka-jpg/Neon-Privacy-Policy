# Neon™ Privacy Policy

**Last Updated:** December 20, 2026  
**Application Name:** Neon™ (`1581587956022513807`)  
**Developer:** okidaa  
**Support Server:** https://discord.gg/nxh  

This Privacy Policy explains what information Neon™ ("the bot" and its web dashboard) accesses and stores when you use it on Discord, why we need it, and how you can remove or opt out of your data at any time.

---

## 1. What Data Neon™ Stores

Neon™ stores the minimum data required to run server moderation, configuration, leveling, and dashboard management:

- **Server Settings & Structure:** Server IDs, channel IDs, role IDs, custom prefix settings, AntiNuke trusted/extra-owner IDs, AutoMod and AntiSwear filter rules, Welcomer/Leveling/Ticket templates, and structural server backup snapshots (channels, roles, permission overwrites, bans, and webhooks—never chat histories).
- **Moderation Records:** User IDs, warning counts/reasons, active mute or jail role restore states, and temporary undo rollback entries so moderators can reverse mistakes or unauthorized changes.
- **Activity & Progression Counters:** User IDs with numeric XP/levels, numeric daily message counts (automatically pruned after 14 days), and invite counts when enabled by server staff.
- **Web Dashboard Sign-In (Discord OAuth2):** When you sign in to the Neon™ dashboard, Discord shares your user ID, username, avatar/banner, verified account status, email address, and your server list/permissions so we know which servers you are allowed to manage.
- **User Preferences:** Saved favorite music tracks and optional dashboard bio text.

---

## 2. How Privileged Intent Data Is Handled

- **Message Content Intent:** Message content, embeds, and attachments are inspected strictly in memory in real time for server-configured moderation and automation (AutoMod link/mention/caps/spam filtering, banned word filter, image hash/OCR raid blocking, media-only channel checks, sticky messages, AutoResponder triggers, and custom prefix commands). Neon™ does not save message content to an off-platform database, and never uses Discord messages to train AI or machine learning models.
- **Server Members Intent:** Used in real time for join/leave greetings, AutoRole assignment, AntiNuke protection (blocking unauthorized bot adds, kicks, and dangerous role grants), invite tracking, and moderation commands.
- **Presence Intent (if enabled):** Checked on demand only when someone runs `/membercount` to count Online / Idle / DND / Offline totals. User online statuses and activities are never written to disk or saved in any database.

---

## 3. Opt-Out & Data Deletion

Users can opt out or wipe their data directly in Discord without leaving any server:

- `n!privacy optout` — Stops message stat counting, XP progression, per-user presence status breakdown, and temporary in-memory deleted-message caching for your account.
- `n!privacy optin` — Re-enables XP and message counting.
- `n!privacy delete` — Permanently removes your stored user profile, favorite tracks, and guild XP/message records.

Server administrators can also turn off logging, leveling, tracking, or delete saved backups at any time using bot commands or the web dashboard. To request manual removal of any stored records, join **https://discord.gg/nxh** and message the developer (**okidaa**). Requests are handled within 7 days.

---

## 4. Data Sharing & Retention

Neon™ does not sell, rent, or share user data with third parties, advertisers, or data brokers. Data is retained only while the bot remains in a server or until deleted by a user or server admin. Web dashboard sessions use signed HttpOnly cookies with short lifetimes.
