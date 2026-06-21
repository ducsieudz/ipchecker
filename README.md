# IP Fraud Checker

Simple Next.js app that shows the visitor public IP and checks it with the Scamalytics IP Fraud Risk API.

## Setup

1. Install dependencies:

```bash
npm install
```

2. Copy `.env.example` to `.env.local`.

3. Fill your real Scamalytics values:

```env
SCAMALYTICS_USER=your_username_here
SCAMALYTICS_KEY=your_api_key_here
SCAMALYTICS_HOST=https://api11.scamalytics.com/v3
```

Use `api12` if your account is on the EU node:

```env
SCAMALYTICS_HOST=https://api12.scamalytics.com/v3
```

4. Run:

```bash
npm run dev
```

5. Open:

```txt
http://localhost:3000
```

## Vercel

Add these variables in Vercel Project Settings → Environment Variables:

- `SCAMALYTICS_USER`
- `SCAMALYTICS_KEY`
- `SCAMALYTICS_HOST` optional


## Update

This version keeps the fixed UI and adds a compact fraud risk meter under the result cards.
