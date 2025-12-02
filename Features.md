# 🎨 ChatHead System

Complete documentation for the ChatHead system - display player heads in chat.

---

## 📖 Overview

The ChatHead system displays **8x8 pixel player heads** directly in chat messages, providing a visual identifier for each player.

**Example:**
```
[👤] Steve: Hello everyone!
 ↑ Player's head appears here
```

---

## ✨ Features

- ✅ **8x8 player heads** in chat
- ✅ **Automatic resource pack** distribution
- ✅ **Offline mode support** (cracked servers)
- ✅ **Bedrock Edition detection** (auto-disable for Bedrock players)
- ✅ **Multiple skin sources** (Mojang, Minotar, Crafatar)
- ✅ **Smart caching** with LRU eviction (v1.15.1+)
- ✅ **Stale-while-revalidate** for smooth UX
- ✅ **Skin overlay support** (hats, jackets)
- ✅ **Memory efficient** (configurable cache size)

---

## 🚀 Quick Start

### 1. Enable ChatHeads

```yaml
chathead:
  enabled: true
  skin-source: AUTO
  cache-time-minutes: 5
  max-cache-size: 5000
```

### 2. Configure Resource Pack

```yaml
chathead:
  resourcepack:
    auto-send: true
    url: "https://github.com/tremeq/SupremeChat-Fork/raw/master/chathead/ChatHeadFont.zip"
```

### 3. Restart & Test

1. Restart server
2. Join and accept resource pack
3. Send chat message
4. See your head! ✅


---

## 💬 Private Messages

Complete private messaging system with modern features.

**Key Features:** /msg, /reply, /socialspy, sound notifications, hover tooltips, PlaceholderAPI support

---

## 🎮 Chat Games

Interactive mini-games: Math Challenge, Trivia, Word Unscrambler with configurable rewards and automatic scheduling.

---

## 📢 Chat Channels - Multi-channel chat with permissions, radius support, per-channel formatting

## 🛡️ Chat Filters - Spam, caps, banned words with configurable actions

## 🤖 Anti-Bot System - Join rate limiting, new player restrictions, auto-kick

## 🎨 Hover & Click Events - Interactive tooltips and click actions  

## 😀 Emoji System - Custom emoji codes and Unicode support

## 🏷️ Mention System - @Player mentions with notifications

## 💀 Death Messages - Customizable messages per death cause

## 🔗 Discord Integration - DiscordSRV chat sync

---

## 🔧 Additional Features

- Group-Based Formatting
- Color Codes & RGB (1.16+)
- Command Cooldowns
- Logging & Audit

---

## 📊 Performance

- Async skin fetching
- LRU cache eviction
- UUID-based mapping
- Stale-while-revalidate pattern

---

## 🔐 Security (v1.15.1)

- ✅ FIXED: Command Injection (RCE)
- ✅ FIXED: Memory leaks
- ✅ ADDED: Input validation

**Details:** [Security Fixes](Security-Fixes)

---

## 🌐 Compatibility

**Server:** Spigot/Paper 1.8.8-1.21.8, Purpur 1.16+
**Special:** Offline mode, Bedrock (Floodgate), Bungeecord/Velocity
**Required:** Vault, PlaceholderAPI
**Optional:** DiscordSRV, Floodgate, LuckPerms

---

## 📚 Related Documentation

- [ChatHead System](ChatHead-System)
- [Configuration](Configuration)
- [Commands & Permissions](Commands-and-Permissions)
- [Placeholders](Placeholders)
- [Troubleshooting](Troubleshooting)
- [Security Fixes](Security-Fixes)

---

**Features Version:** 1.0 | **Updated:** December 2025 | **Total:** 11 systems + 20+ features
