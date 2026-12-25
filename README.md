# Pirate Chain Static Media Host (`media.piratechain.com`)

Dedicated static media repository served via GitHub Pages + Cloudflare for `piratechain.com` blog archive images and cached YouTube thumbnails. All images are resized (<=1280px blog, <=640px thumbnails), WebP-compressed, and named with SEO-friendly slugs.

## Structure
- `blog/<post-slug>/*.webp`: Optimized self-hosted blog covers and inline images (716 files)
- `youtube/<title-slug>-<id>.webp`: Optimized build-time cached YouTube video thumbnails (167 files)
- `archive/`: Preserved legacy WordPress files:
  - `pirate-report.pdf` (included; referenced by `/blog/code-security-review-pirate-wallet/`)
  - `Wallet_Promo-1_Final.mp4` (optional manual copy from WordPress before retiring old host; referenced by `/blog/pirate-chain-may-update/`)

## GitHub Pages Setup
1. Open **Settings -> Pages -> Build and deployment -> Source: Deploy from a branch (`main` / `/(root)`)**.
2. In Cloudflare DNS for `piratechain.com`, create a `CNAME` record:
   - Type: `CNAME` | Name: `media` | Target: `piratenetwork.github.io` | Proxy: DNS only (grey cloud) while GitHub issues TLS.
3. Wait for GitHub Pages DNS check + TLS certificate, enable **Enforce HTTPS**, then optionally switch Cloudflare Proxy to Proxied (orange cloud) with SSL mode **Full (strict)** and a 1-year edge cache rule.
