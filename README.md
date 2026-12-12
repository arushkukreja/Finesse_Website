# Finesse website

Marketing site for [Finesse](https://finessefinance.us), an iOS personal finance app that watches your money and flags what changed.

**Live:** https://finessefinance.us · [App Store](https://apps.apple.com/us/app/finesse-finance/id6771177015)

## What's here

- `index.html`: landing page
- `support.html`, `privacy.html`, `terms.html`: support and legal pages
- `api/waitlist.js`: waitlist signup endpoint with rate limiting
- `supabase/migrations/`: database changes for the waitlist
- `vercel.json`: redirects and security headers

## Stack

Static HTML, a Vercel Function and Supabase.

## Run locally

Requires Node.js 22 or later and the Vercel CLI.

```bash
npm run dev
npm run check
```
