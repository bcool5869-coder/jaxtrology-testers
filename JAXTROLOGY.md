# Testing Jaxtrology on phones and tablets

This copy of mobile-agent-testers tests the Jaxtrology website (repo `jaxtrology`, branch
`rust-on-vercel`) in phone and tablet browsers. Only the **web** testers are used.

## Testers (personas.json, `"platform": "web"`)

| Id | Device | Extra |
|---|---|---|
| tom | iPhone SE | small screen |
| amelie | Pixel 7 | French, dark mode |
| lena | iPhone 15 Pro Max | German, reduced motion |
| arjun | Galaxy S24 | high contrast |
| priya | iPad Mini | Hindi |
| dev | Galaxy Tab S9 landscape | dark mode |
| sameer | iPhone 15 landscape | |
| meera | Galaxy A55 | Hindi, dark mode, high contrast |

Each goal is a Jaxtrology task (make a chart, read the tabs, switch to Hindi...). Plan: run these
8 first; then add more web testers (any Playwright 1.58 device name in `device.emulate`) up to 20.

## 1. One-time setup (owner only)

Stores the Claude token as a repo secret; nobody else should handle it.

```powershell
claude setup-token        # copy the sk-ant-oat... token
cd D:\jaxtrology-testers; powershell -ExecutionPolicy Bypass -File .\setup.ps1   # choose 1, paste
```

The private key that decrypts results stays in `%USERPROFILE%\.mobile-agent-testers\`.

## 2. Start an unlocked test copy of the app (Windows)

The testers cannot log in, so the test copy runs **without** the password, with an empty
separate database holding only the two sample charts. Never point the testers at the real,
locked site and never put a password or bypass key in run inputs (they are public).

```powershell
cd D:\jaxtrology\rust; cargo build --release -p jax-server
cd D:\jaxtrology\frontend; npm run build
$env:APP_PASSWORD=''; $env:SESSION_SECRET=''; $env:PORT='8000'
$env:JAXTROLOGY_DB="$env:TEMP\jax-test-charts.db"; Remove-Item $env:JAXTROLOGY_DB -ErrorAction SilentlyContinue
$env:SEED_CHARTS = Get-Content D:\jaxtrology\backend\seed_charts.json -Raw
Start-Process D:\jaxtrology\rust\target\release\jax-server.exe -WorkingDirectory D:\jaxtrology\rust
Start-Process node -ArgumentList 'node_modules\next\dist\bin\next','start','-p','3100' -WorkingDirectory D:\jaxtrology\frontend
Invoke-RestMethod http://localhost:3100/api/auth    # expect authRequired = False
D:\tools\cloudflared\cloudflared.exe tunnel --no-autoupdate --url http://localhost:3100
```

The tunnel prints a `https://....trycloudflare.com` address. The website forwards `/api` to
port 8000 (`BACKEND_URL` in `frontend/next.config.ts`). A fresh address can take a minute to
resolve locally; check it with `curl --doh-url https://1.1.1.1/dns-query <address>/api/auth`.

## 3. Run the testers

```powershell
gh workflow run agent-testers.yml -f android_personas=none -f ios_personas=none `
  -f web_personas=tom,amelie,lena,arjun,priya,dev,sameer,meera `
  -f web_url=https://<address>.trycloudflare.com -f model=haiku
gh run watch
bash scripts/collect.sh <run id>     # decrypts reports into runs/<id>/SUMMARY.md
```

Keep the laptop, both servers and the tunnel running until the run ends (about 20-30 min).

## 4. Close everything

Stop the tunnel (Ctrl+C), then the two servers by their process ids. Do not kill processes by
name: other node servers may be running.

## Next

Turn the findings into the redesign list in `jaxtrology/HANDOFF.md` section 2, build the redesign
on its own branch, then run the same 8 testers again and compare.
