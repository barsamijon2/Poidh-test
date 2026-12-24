# poidh #351 — 3D Scrollytelling Agentic Onboarding Audit

Standalone, open-source WebGL 3D scrollytelling website built for [poidh Arbitrum bounty #351](https://poidh.xyz/arbitrum/bounty/351).

## Status and disclosure
This is a human-assisted run, not a fully autonomous one. The operator handles GitHub uploads. No claim has been submitted and no transaction has been sent.

## Local preview
Serve the folder over HTTP so `fetch("./data/run-evidence.json")` works:

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Deploy
In **Settings → Pages**, set Source to **GitHub Actions**, then push to `main`.

## License
MIT
