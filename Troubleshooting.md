# 🔧 Troubleshooting

## Common Issues

### ChatHeads Not Showing

**Solutions:**
1. Check config: `chathead.enabled: true`
2. Player must accept resource pack
3. Verify URL in config is accessible
4. For Bedrock players: `disable-for-bedrock: true`

### High Memory Usage

**Solutions:**
1. Reduce cache size:
```yaml
chathead:
  max-cache-size: 2000
```

2. Increase cache time:
```yaml
chathead:
  cache-time-minutes: 10
```

### Plugin Not Loading

**Solutions:**
1. Check Java version: `java -version` (need Java 8+)
2. Install Vault and PlaceholderAPI
3. Check console for errors
4. Verify server version: Spigot/Paper 1.8.8-1.21.8

### Commands Not Working

**Solutions:**
1. Check permissions: `/lp user YourName permission check supremechat.chat`
2. Grant permission: `/lp user YourName permission set supremechat.chat true`
3. Use `/supremechat reload` to reload config

### Config Not Reloading

**Solutions:**
1. Use: `/supremechat reload`
2. Check YAML syntax at [yamllint.com](https://www.yamllint.com/)
3. Restart server if reload doesn't work

## Debug Mode

Enable detailed logging:
```yaml
debug-mode: true
```

Check logs:
```bash
tail -f logs/latest.log | grep SupremeChat
```

## Need Help?

- Check [Installation](Installation) guide
- See [Configuration](Configuration) reference
- Report bugs: [GitHub Issues](https://github.com/tremeq/SupremeChat-Fork/issues)

For detailed troubleshooting, see complete documentation.
