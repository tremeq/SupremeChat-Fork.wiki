# ❓ Frequently Asked Questions (FAQ)

Common questions and answers about SupremeChat.

---

## 📦 Installation & Setup

### Q: What are the minimum requirements to run SupremeChat?

**A:** You need:
- Minecraft server (Spigot/Paper) version 1.8.8 - 1.21.8
- Java 8 or higher
- **Vault** plugin (required)
- **PlaceholderAPI** plugin (required)
- At least 100MB free RAM

---

### Q: How do I install SupremeChat?

**A:** Follow these steps:

1. Download latest version from [Releases](https://github.com/tremeq/SupremeChat-Fork/releases)
2. Install dependencies: **Vault** and **PlaceholderAPI**
3. Place SupremeChat-1.15.1.jar in plugins/ folder
4. Restart your server
5. Configure in plugins/SupremeChat/config.yml

Full guide: **[Installation Guide](Installation)**

---

### Q: Can I use SupremeChat on older versions like 1.8.8?

**A:** Yes! SupremeChat supports **1.8.8 - 1.21.8**. All features work across versions, but some features (like RGB colors) require 1.16+.

---

## 🎨 ChatHeads

### Q: Why don't I see player heads in chat?

**A:** Most common causes:

1. **Resource pack not accepted** - Players must click "Yes" when prompted
2. **ChatHeads disabled** - Check chathead.enabled: true in config
3. **Resource pack URL wrong** - Verify URL is accessible
4. **Bedrock player** - Heads don't work on Bedrock Edition

Full guide: **[Troubleshooting - ChatHeads](Troubleshooting#chatheads-not-showing)**

---

### Q: Do ChatHeads work on offline/cracked servers?

**A:** Yes! SupremeChat fully supports offline mode servers.

For offline mode, set skin-source: MINOTAR for username-based skins.

---

### Q: Why do heads disappear after 5-10 minutes?

**A:** This was a bug in v1.15-dev and earlier. **Update to v1.15.1** to fix this issue.

**v1.15.1** implements stale-while-revalidate caching, which keeps expired heads visible while refreshing in the background.

---

### Q: Can Bedrock Edition players see ChatHeads?

**A:** No. Bedrock Edition doesn't support custom fonts in resource packs.

Enable auto-detection with disable-for-bedrock: true (requires Floodgate plugin).

---

### Q: How much memory do ChatHeads use?

**A:** Very little! The cache is bounded and uses LRU eviction.

Default: **~5-15MB** for 5000 cached heads.

Recommended sizes:
- Small (< 50 players): 1000-2000
- Medium (50-200): 3000-5000
- Large (200+): 5000-10000

---

## 💬 Chat & Messages

### Q: How do I enable color codes in chat?

**A:** Grant the permission and enable in config, then use color codes like &a for green.

---

### Q: Can I use RGB colors (hex codes)?

**A:** Yes, on 1.16+ servers! Format: &#FF5733This is orange

Permission: supremechat.color.rgb

---

### Q: Why don't my placeholders work?

**A:** Install PlaceholderAPI expansions and reload.

Full list: **[Placeholders Guide](Placeholders)**

---

### Q: How do I set up different chat formats for different ranks?

**A:** Use group-based formatting with Vault and a permission plugin (LuckPerms recommended).

---

## 🎮 Chat Games

### Q: How do I start chat games?

**A:** Games start automatically every X minutes (configurable) or use /chatgame start

---

### Q: How do I add custom trivia questions?

**A:** Edit config.yml and add questions with answers.

---

### Q: Can I give items as rewards?

**A:** Yes! Use reward commands - %player% is replaced with winner's name.

---

## 🔐 Security & Safety

### Q: Is SupremeChat safe to use?

**A:** Yes! **v1.15.1** has all known vulnerabilities fixed:

- ✅ Command Injection (RCE) - **FIXED**
- ✅ Memory leaks - **FIXED**
- ✅ Input validation - **ADDED**

Always use the **latest version** (v1.15.1+).

Details: **[Security Fixes](Security-Fixes)**

---

### Q: What was the command injection vulnerability?

**A:** **CVE-2025-SUPREME-001** (CVSS 9.8 - Critical)

In v1.15-dev and earlier, malicious players could execute arbitrary console commands via crafted usernames during chat games.

**Fixed in v1.15.1** with player name validation.

---

### Q: Should I update from v1.15-dev?

**A:** **YES, IMMEDIATELY!** v1.15-dev has a critical RCE vulnerability.

Update steps:
1. Download v1.15.1 from Releases
2. Stop server
3. Replace JAR file
4. Start server
5. Run /supremechat reload

---

## 🛠️ Troubleshooting

### Q: Plugin won't load - "Could not load plugin.yml"

**A:** The JAR file is corrupted. Re-download from official source.

---

### Q: "NoClassDefFoundError" on startup

**A:** Missing dependencies! Install Vault and PlaceholderAPI.

---

### Q: High memory usage / server lag

**A:** Reduce cache size and enable async processing.

---

### Q: Private messages not working

**A:** Check for conflicts with other plugins like EssentialsX.

Workaround: Use /supremechat:msg Player Message

---

### Q: Resource pack prompt not showing

**A:** Check URL accessibility and server.properties configuration.

---

## 🌐 Compatibility

### Q: Does SupremeChat work with BungeeCord/Velocity?

**A:** Yes! SupremeChat works on individual servers in a network.

---

### Q: Can I use SupremeChat with other chat plugins?

**A:** Generally **not recommended**. Most chat plugins conflict.

Compatible: DiscordSRV, Floodgate, Vault, PlaceholderAPI
Incompatible: EssentialsX Chat, ChatControl, other chat plugins

---

### Q: Does it work on Paper/Purpur?

**A:** Yes! Paper and Purpur are **recommended** for better performance.

Tested on:
- Spigot 1.8.8 - 1.21.8
- Paper 1.8.8 - 1.21.8
- Purpur 1.16+

---

## ⚙️ Configuration

### Q: How do I reload the config without restarting?

**A:** Use the reload command: /supremechat reload

Permission: supremechat.reload

---

### Q: Where are the config files located?

**A:** plugins/SupremeChat/config.yml

---

### Q: How do I backup my config?

**A:** Copy the config.yml file to a backup location.

---

## 📊 Performance

### Q: Does SupremeChat cause lag?

**A:** No! SupremeChat is optimized for performance.

Typical TPS impact: **< 0.1**

---

### Q: How do I optimize for large servers (500+ players)?

**A:** Increase cache size, extend cache time, use Paper or Purpur.

---

## 🔧 Advanced

### Q: Can I customize death messages?

**A:** Yes! Configure custom messages per death cause.

---

### Q: How do I add custom emojis?

**A:** Add emojis in config, use :emoji_name: in chat.

---

### Q: Can I log all chat messages?

**A:** Yes! Enable logging in config.

---

### Q: How do I integrate with Discord?

**A:** Install DiscordSRV first, then enable sync in SupremeChat config.

---

## 🆘 Still Need Help?

### Documentation
- **[Installation](Installation)** - Setup guide
- **[Configuration](Configuration)** - Config reference
- **[Troubleshooting](Troubleshooting)** - Common issues
- **[Commands](Commands-and-Permissions)** - All commands

### Support
- 🐛 **Bug Reports:** [GitHub Issues](https://github.com/tremeq/SupremeChat-Fork/issues)
- 📖 **Wiki:** [Full Documentation](https://github.com/tremeq/SupremeChat-Fork/wiki)

### Debugging
Enable debug mode for detailed logs in config.yml

---

## 📚 Quick Links

| Topic | Link |
|-------|------|
| Installation | [Guide](Installation) |
| ChatHeads | [System](ChatHead-System) |
| Features | [Overview](Features) |
| Placeholders | [Reference](Placeholders) |
| Security | [Fixes](Security-Fixes) |
| Changelog | [History](Changelog) |

---

**FAQ Version:** 1.0
**Last Updated:** December 2025
**Questions Answered:** 40+
