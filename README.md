# XSS Practice Labs

A small set of local XSS labs for drilling the full exploitation workflow — built while prepping for the **Burp Suite Certified Practitioner (BSCP)** exam.

## Overview

10 randomized labs covering reflected and DOM-based XSS across different sink contexts (HTML body, attributes, JS strings, `eval`/JSON, `innerHTML`, `document.write`). Each lab independently randomizes whether the page can be framed and whether a WAF is active, so you have to recon every one from scratch.

It ships with its own **exploit server**, **access log**, and a **headless-Chromium victim bot** — steal the victim's `session` cookie and the lab auto-marks solved. Includes a "View source" button per lab and a dark/light theme.

## Screenshots

![Labs home](<img width="1245" height="741" alt="image" src="https://github.com/user-attachments/assets/997367fd-8e5b-4a71-9d11-52c76e88d9be" />)

![Exploit server](<img width="1248" height="945" alt="image" src="https://github.com/user-attachments/assets/edccae67-4a36-4795-9d7c-4e290980d210" />)

## Run it

```bash
git clone <your-repo-url>
cd xss-lab
chmod +x run.sh
./run.sh
```

Then open these two URLs and accept the self-signed cert warning on each:

- **Labs:** https://127.0.0.1:5000/
- **Exploit server:** https://localhost:5001/panel

Requires Python 3.9+ and `python3-venv`. `run.sh` creates a virtualenv, installs the deps, and downloads headless Chromium for the victim bot.
