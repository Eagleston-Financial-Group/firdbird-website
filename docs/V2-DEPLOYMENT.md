# Separate v2 deployment

Preview: https://firdbird-website-v2.fly.dev/

The v2 app uses `fly.v2.toml`, its own form-data environment, and automatic machine stop/start with zero machines required while idle. Production remains on the main app.

To deploy the v2 branch:

```powershell
fly deploy --config fly.v2.toml --app firdbird-website-v2 --remote-only --ha=false --wait-timeout 5m
```

Database connection settings are stored only as the app's runtime secrets.
