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

## ⚙️ Configuration

### Basic Settings

```yaml
chathead:
  enabled: true                    # Enable/disable ChatHeads
  skin-source: AUTO                # AUTO, MOJANG, MINOTAR, CRAFATAR
  cache-time-minutes: 5            # Cache duration
  max-cache-size: 5000             # Max cached heads (v1.15.1+)
  use-overlay-by-default: true     # Show second skin layer
  disable-for-bedrock: true        # Hide for Bedrock players
```

### Resource Pack Settings

```yaml
chathead:
  resourcepack:
    auto-send: true                # Auto-send to players
    url: "https://github.com/tremeq/SupremeChat-Fork/raw/master/chathead/ChatHeadFont.zip"
    prompt: "&aDownload resource pack to see player heads!"
    force: false                   # Kick if declined (not recommended)
```

---

## 🌐 Skin Sources

### AUTO (Recommended)

Automatically detects online/offline mode:
- **Online mode** → Uses Mojang API (UUID-based)
- **Offline mode** → Uses Minotar (username-based)

```yaml
skin-source: AUTO
```

### MOJANG

Official Minecraft API - most accurate skins.

```yaml
skin-source: MOJANG
```

**Pros:** Official, accurate, UUID-based
**Cons:** Requires online mode, rate limits

### MINOTAR

Works in offline mode with username-based lookup.

```yaml
skin-source: MINOTAR
```

**Pros:** Offline mode support, no rate limits
**Cons:** Updates slower
**Best for:** Cracked servers

### CRAFATAR

Alternative to Mojang with higher rate limits.

```yaml
skin-source: CRAFATAR
```

**Pros:** Higher limits, cached/optimized
**Cons:** Requires online mode
**Best for:** Large servers

---

## 💾 Cache System (v1.15.1+)

### How It Works

**NEW in v1.15.1 - Stale-while-revalidate:**

1. **First message:** Async fetch → Cache head
2. **Within 5 min:** Return cached (instant) ✅
3. **After 5+ min:** Return stale cache + refresh in background ✅
4. **Cache full:** LRU eviction removes oldest

**Result:** Heads ALWAYS show, never empty! 🚀

### Cache Configuration

```yaml
chathead:
  cache-time-minutes: 5      # How long heads stay fresh
  max-cache-size: 5000       # Maximum cached heads
```

### Recommended Cache Sizes

| Server Size | Players | Cache Size | Memory |
|-------------|---------|-----------|---------|
| Tiny | < 20 | 500-1000 | ~2-5 MB |
| Small | 20-50 | 1000-2000 | ~5-10 MB |
| Medium | 50-200 | 3000-5000 | ~15-25 MB |
| Large | 200-500 | 5000-10000 | ~25-50 MB |
| Huge | 500+ | 10000-15000 | ~50-75 MB |

**Formula:** ~5 KB per cached head

---

## 🎮 Bedrock Edition Support

### Auto-Detection (Recommended)

Requires **Floodgate** plugin.

```yaml
chathead:
  disable-for-bedrock: true
```

**How it works:**
1. Bedrock player joins via Geyser
2. SupremeChat detects Bedrock client
3. ChatHeads auto-disabled for them
4. They see normal chat (no heads)

**Why?** Bedrock can't display custom fonts.

---

## 🌍 Offline Mode (Cracked Servers)

### Configuration

```yaml
chathead:
  enabled: true
  skin-source: AUTO  # Auto-detects offline mode
  # OR
  skin-source: MINOTAR  # Force username-based
```

**How it works:**
- Uses **player name** instead of UUID
- Fetches from Minotar
- Works with cracked accounts ✅

**Cache keys:**
- Online: `uuid:123e4567-...:true`
- Offline: `name:steve:true`

---

## 🐛 Troubleshooting

### Heads Not Showing

**Symptom:** Text instead of heads

**Solutions:**

1. **Check config enabled:**
```yaml
chathead:
  enabled: true
```

2. **Players must accept pack:**
   - Prompt appears on join
   - Click "Yes" to download
   - Check F3 for resource pack indicator

3. **Verify URL accessible:**
```bash
curl -I "https://github.com/tremeq/SupremeChat-Fork/raw/master/chathead/ChatHeadFont.zip"
# Should return 200 OK
```

### Bedrock Players See Garbled Text

**Solution:**
```yaml
chathead:
  disable-for-bedrock: true
```

Requires Floodgate for auto-detection.

### High Memory Usage

**Solution 1 - Reduce cache:**
```yaml
chathead:
  max-cache-size: 2000
```

**Solution 2 - Longer expiration:**
```yaml
chathead:
  cache-time-minutes: 10
```

### Offline Mode Not Working

**Solution:**
```yaml
chathead:
  skin-source: MINOTAR
```

**Verify Minotar works:**
```bash
curl "https://minotar.net/avatar/Steve/8"
```

---

## 📚 Advanced

### Merge with Custom Resource Pack

If you have existing custom pack:

1. Download ChatHeadFont.zip
2. Extract both packs
3. Copy `assets/minecraft/font/` from ChatHeadFont
4. Merge `assets/minecraft/font/default.json`
5. Repackage and host merged pack

```yaml
chathead:
  resourcepack:
    url: "https://your-server.com/merged-pack.zip"
```

### Performance Optimization

**Best settings:**
```yaml
chathead:
  max-cache-size: 10000       # Large cache
  cache-time-minutes: 5       # Moderate expiration
  skin-source: CRAFATAR       # Fastest API
```

**Expected:**
- Cache hit rate: > 90%
- Avg fetch time: < 200ms
- Memory usage: < 50MB

---

## 🔄 Version Changes

### v1.15.1 (December 2025)

**FIXED:** ChatHead display after cache expiration

**Before:**
- Heads disappeared after 5+ min
- Empty on first message
- Showed on second message

**After:**
- Stale heads shown immediately
- Background refresh
- Always visible ✅

**Changes:**
- Removed aggressive cache cleanup
- Implemented stale-while-revalidate
- Added `max-cache-size` config
- LRU eviction for memory control

See: [ChatHead-Fix](ChatHead-Fix) for technical details

---

## 📖 Related Documentation

- **[Installation](Installation)** - Setup guide
- **[Configuration](Configuration)** - All config options
- **[ChatHead-Fix](ChatHead-Fix)** - v1.15.1 fix details
- **[Troubleshooting](Troubleshooting)** - Common issues
- **[Placeholders](Placeholders)** - All placeholders

---

**ChatHead System Documentation**
**Version:** 1.0
**Last Updated:** December 2025
**Supports:** SupremeChat v1.15.1+
