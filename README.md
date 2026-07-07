# site-access

A [Claude Code](https://claude.com/claude-code) skill: manage **Cloudflare Access**
for your self-hosted sites entirely via API — email allowlists, One-time PIN login,
protecting new sites — so your agent never has to fight the (heavily bot-protected)
Cloudflare dashboard.

Born from a real debugging session: a friend couldn't log into an allowlisted site.
The allowlist was perfect — the account simply had no "One-time PIN" login method
enabled, so the login page demanded a Cloudflare account he didn't have. Every gotcha
we hit on the way (policy-not-attached, `allowed_idps` pinning, token self-escalation,
App-Bound Encryption killing cookie import) is documented in the skill so your agent
doesn't repeat them.

## Install

```bash
mkdir -p ~/.claude/skills/site-access
curl -o ~/.claude/skills/site-access/SKILL.md \
  https://raw.githubusercontent.com/bockybocky/site-access/main/SKILL.md
```

Then do the one-time token setup described at the top of the skill, and ask your
agent things like:

- "who can access my staging site?"
- "add alice@example.com to the dashboard allowlist"
- "protect the new site at admin.example.com"
- "bob says he can't log in" ← the skill knows the usual suspects

## 中文說明

這是「網站門禁」skill 的通用版：讓 Claude Code 全程用 API 管理 Cloudflare Access——
誰能進哪個站（email 白名單）、One-time PIN 登入、幫新站裝門禁——不必碰擋機器人擋最兇的
Cloudflare dashboard。

起源是一場真實除錯：朋友進不去白名單裡的站，根因不是白名單設錯，是帳號預設沒開
One-time PIN，登入頁只給「用 Cloudflare 帳號登入」。路上踩的每個坑都寫進 skill，
你的 agent 不用再踩一次。

## License

MIT
