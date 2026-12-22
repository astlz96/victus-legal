# Privacy Policy — Victus

**Last updated:** December 22, 2026

This Privacy Policy explains what data **Victus** ("the Bot") collects, how it is stored, and how you can request deletion.

## 1. Data We Collect
Depending on enabled features, the Bot may store:
- **Identifiers:** Guild IDs, channel IDs, role IDs, and user IDs (isolated per `guildId`).
- **Moderation & Security Records:** Sequential moderation case IDs, warning/punishment metadata, reasons, timestamps, and anti-nuke configuration/logs.
- **Tickets & Transcripts:** Ticket metadata, claim status, and exported ticket transcripts stored in MongoDB when enabled by server staff.
- **Engagement & Utility State:** Leveling/XP counters, AFK messages, poll/giveaway entries, and persistent temporary voice channel settings.
- **Temporary Cache:** Short-lived cooldowns, rate-limit keys, and session state in Redis (or in-memory fallback).

## 2. Purpose of Processing
Data is used strictly to execute requested slash commands, enforce guild-scoped configurations, prevent abuse, and maintain moderation accountability. We do not sell personal data or use it for advertising.

## 3. Storage & Retention
- Persistent data is stored in **MongoDB**; transient state is stored in **Redis**.
- Records remain until removed by server administrators, expiration of a feature (such as AFK or temporary voice state), or a deletion request.

## 4. Data Deletion & Privacy Controls
- Users and server admins can use the Bot's privacy/data-deletion commands where available.
- To request manual removal of guild or user records, contact the developer team through the official support channel with the relevant `guildId` or `userId`.

## 5. Security
Access to databases, tokens, and hosting environments is restricted to authorized maintainers. No system can guarantee absolute security against third-party breaches.
