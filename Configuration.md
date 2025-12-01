# ⚙️ Configuration Guide

## Main Config (config.yml)

### ChatHead System

```yaml
chathead:
  enabled: true
  skin-source: AUTO  # AUTO, MOJANG, MINOTAR, CRAFATAR
  cache-time-minutes: 5
  max-cache-size: 5000  # v1.15.1+
  use-overlay-by-default: true
  disable-for-bedrock: true
```

### Chat Format

```yaml
chat-format: "&7[&aLvl {level}&7] &r{prefix}{displayname}&r: {message}"
```

### Private Messages

```yaml
private-messages:
  enabled: true
  format: "&d[PM] &7{sender} → {receiver}: &f{message}"
```

### Anti-Bot

```yaml
anti-bot:
  enabled: true
  chat: true
  delay-seconds: 3
```

## Recommended Cache Sizes

| Server Size | Cache Size | Memory |
|-------------|-----------|---------|
| < 50 players | 1000-2000 | ~5-10 MB |
| 50-200 | 3000-5000 | ~15-25 MB |
| 200+ | 5000-10000 | ~25-50 MB |

For full configuration options, see complete documentation.
