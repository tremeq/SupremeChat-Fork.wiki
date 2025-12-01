# 📝 Placeholders Reference

Complete list of all placeholders available in SupremeChat.

## SupremeChat Internal Placeholders

### Player Information
- `{player}` - Player username
- `{displayname}` - Player display name
- `{level}` - Player XP level
- `%name%` - Player name (legacy)
- `%xp%` - XP level (legacy)

### Location
- `{world}` - World name
- `{x}`, `{y}`, `{z}` - Coordinates
- `%world%`, `%x%`, `%y%`, `%z%` - Legacy coordinates

### Player Status
- `{gamemode}` - Current gamemode
- `{flying}` - Is flying (true/false)
- `%gamemode%`, `%flying%` - Legacy status

### Chat System
- `{message}` - Chat message content
- `{prefix}` - Vault permission prefix
- `{suffix}` - Vault permission suffix

## Vault Placeholders

Requires Vault + permission plugin (LuckPerms, etc).

- `%vault_prefix%` - Player prefix
- `%vault_suffix%` - Player suffix

## PlaceholderAPI Placeholders

SupremeChat supports ALL PlaceholderAPI placeholders!

### Common PAPI Placeholders
- `%player_name%` - Player username
- `%player_health%` - Current health
- `%player_level%` - XP level
- `%player_ping%` - Player ping (ms)
- `%player_world%` - Current world
- `%server_online%` - Online players
- `%vault_eco_balance%` - Player balance

Install expansions: `/papi ecloud download Player`

Full list: https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders

## Private Messages Placeholders

For `/msg` and `/reply` formatting:

- `%sender_name%` - Message sender
- `%sender_displayname%` - Sender display name
- `%receiver_name%` - Receiver name
- `%receiver_displayname%` - Receiver display name
- `%message%` - PM content

## Chat Games Placeholders

- `%game_name%` - Game type
- `%game_question%` - Game question
- `%player%` - Winner name
- `%answer%` - Correct answer

## Usage Examples

### Basic Chat Format
```yaml
format: '&7[{level}] {prefix}{displayname}&r: {message}'
```

### With PlaceholderAPI
```yaml
format: '%luckperms_prefix%{displayname} &8[%player_ping%ms]&7: {message}'
```

### Hover Events
```yaml
hover:
  string:
    - '&7World: %world%'
    - '&7Rank: %vault_prefix%'
    - '&7Level: {level}'
    - '&7Health: %player_health%'
```

### Private Messages
```yaml
private-messages:
  format:
    sender: "&d[You -> %receiver_name%] &f%message%"
    receiver: "&d[%sender_name% -> You] &f%message%"
```

## Troubleshooting

### Placeholders Not Working

1. **Install PlaceholderAPI:**
```
/papi ecloud download Player
/papi reload
```

2. **Test placeholder:**
```
/papi parse YourName %player_name%
```

3. **Check Vault installed** for `%vault_prefix%`

### Vault Placeholders Empty

1. Install Vault plugin
2. Install permission plugin (LuckPerms)
3. Set prefixes: `/lp group admin meta setprefix "&c[Admin] "`

## Related Documentation

- **[Configuration](Configuration)** - Configure chat formats
- **[Commands](Commands-and-Permissions)** - All commands

**Last Updated:** December 2025
**Total Placeholders:** 50+ (plus all PAPI expansions)
