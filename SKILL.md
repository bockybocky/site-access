---
name: site-access
description: >
  Site gatekeeper — manage Cloudflare Access for your self-hosted sites entirely via API,
  no dashboard clicking: email allowlists (who can enter which site), login methods
  (One-time PIN), protecting new sites, DNS records. Trigger phrases: "add X to the
  allowlist", "who can access {site}", "protect this new site", "X can't log in",
  "revoke X's access". Use when the user wants to grant/revoke someone's access,
  audit access lists, or put a new site behind Cloudflare Access.
---

# site-access — Cloudflare Access ops, API-only

> Why API-only: Cloudflare's own dashboard is among the most bot-protected pages on
> the internet — automated browsers hit an infinite challenge loop, and importing your
> real browser's cookies is blocked by Chrome/Edge App-Bound Encryption. The API
> token is the only automation path that works. It also survives UI redesigns.

## One-time setup (human does this once)

1. Dashboard → My Profile → API Tokens → **Create Custom Token** with:
   - `Account | Access: Apps and Policies | Edit`
   - `Account | Access: Organizations, Identity Providers, and Groups | Edit`
   - `Zone | DNS | Edit` (your zone)
2. Save to `~/.env`:
   ```
   CLOUDFLARE_API_TOKEN=cfut_...
   CLOUDFLARE_ACCOUNT_ID=...
   ```
   No account ID handy? Derive it: `GET /zones?name=your-domain.com` → `result[0].account.id`
   (a scoped token often cannot list `/accounts` directly — this is the workaround).
3. Never print the token unmasked (show first 4 + last 4 only).

## API base (shared by every operation)

```python
import json, urllib.request
from pathlib import Path
env = (Path.home()/".env").read_text().splitlines()
TOK  = [l.split("=",1)[1].strip() for l in env if l.startswith("CLOUDFLARE_API_TOKEN=")][0]
ACCT = [l.split("=",1)[1].strip() for l in env if l.startswith("CLOUDFLARE_ACCOUNT_ID=")][0]
H = {"Authorization": f"Bearer {TOK}", "Content-Type": "application/json"}
def api(p, method="GET", body=None):
    req = urllib.request.Request("https://api.cloudflare.com/client/v4"+p, headers=H,
        method=method, data=json.dumps(body).encode() if body else None)
    try: return json.load(urllib.request.urlopen(req, timeout=20))
    except urllib.error.HTTPError as e: return json.load(e)
```

## Operations

### 1. Audit — who can enter which site (read-only, safe anytime)
`GET /accounts/{ACCT}/access/apps` → for each app print `name`, `domain`, and
`policies[].include[].email.email`.

### 2. Allow someone (add an email to a site)
1. Find the app id from the audit call.
2. Create a NEW policy attached to that app (do not edit existing ones):
   `POST /accounts/{ACCT}/access/apps/{app_id}/policies`
   `{"name":"allow {person}","decision":"allow","include":[{"email":{"email":"<full email>"}}]}`
3. Read back to verify.
- **Iron rule**: the email must be given verbatim by the user. Never guess or
  autocomplete an allowlist address — a mistyped allowlist is an open door.
- Revoke = DELETE that person's policy only. **Never delete the owner's own allow policy.**

### 3. Protect a new site
1. Make sure the hostname resolves (tunnel ingress + DNS record; if using
   `cloudflared` as a Windows service, note that restarting it requires elevation —
   an unelevated `net stop` fails silently and your config change never takes effect).
2. `POST /accounts/{ACCT}/access/apps`
   `{"name":"<site>","domain":"<sub.your-domain.com>","type":"self_hosted","session_duration":"720h","allowed_idps":[]}`
3. Attach an allow policy (op 2).
4. Verify from outside: `curl -s -i https://<sub>.your-domain.com/` must return
   `302 → <team>.cloudflareaccess.com`.

### 4. Login methods — One-time PIN (the gotcha that breaks everything)
`GET/POST /accounts/{ACCT}/access/identity_providers`; OTP = `{"type":"onetimepin","config":{}}`.
Allowlisted visitors need **no Cloudflare account** — they enter their email, receive
a 6-digit code, and they are in.

## Verify-after-every-change SOP
1. API read-back of the mutation (never trust a 200 alone).
2. External curl: protected site → 302 to `*.cloudflareaccess.com`; other sites unaffected.
3. Identity-provider changes take **1–2 minutes to propagate** — poll with a loop
   before declaring failure.

## Hard-won gotchas (each one cost real debugging time)

- **Fresh Zero Trust accounts do NOT have One-time PIN enabled.** The login page
  shows only "Sign in with Cloudflare" — anyone without a Cloudflare account is
  locked out even though your allowlist is perfect. Enable OTP first (op 4).
- **A policy that is not attached to an application does nothing.** Tell-tale sign
  on the policy page: "Used by applications: --". Reusable policies are objects;
  the application is what binds a domain to them.
- **`allowed_idps: []` means "accept all login methods".** If an app was pinned to
  specific IdPs before you added OTP, clear the list.
- **A token cannot escalate its own permissions.** Adding permissions to the token
  is dashboard-only, by the account owner. (Editing permissions keeps the same
  token string; only "roll" changes it.)
- **Do not bother automating the Cloudflare dashboard.** The challenge loop defeats
  headless and headed automation alike; cookie import from Chrome/Edge fails on
  App-Bound Encryption. API or human hands — nothing in between.

## Boundaries

- Grant/revoke only on the user's explicit instruction (who, which site, full email).
  Audits are read-only and safe to run proactively.
- Back up your tunnel config before touching ingress — one bad edit takes down
  every site behind the tunnel.
