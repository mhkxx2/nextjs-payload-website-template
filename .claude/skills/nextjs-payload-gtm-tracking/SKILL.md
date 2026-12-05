---
name: nextjs-payload-gtm-tracking
description: Add Google Tag Manager and lead conversion tracking (form submit, WhatsApp click, phone call click) to a Next.js + Payload CMS website, wired to GA4 and Google Ads conversions via GTM.
---

# GTM + conversion tracking for Next.js + Payload websites

Use this when a Next.js (App Router) + Payload CMS site needs Google Tag Manager installed, a GTM ID or custom head scripts editable from Payload admin, or Google Ads / GA4 conversions for leads (form submit, WhatsApp click, phone click).

Never write real container IDs, conversion IDs/labels, account emails or secrets into code comments, docs or commits. IDs belong in `.env` or Payload admin.

## 0. Ask / confirm first

- Site URL, where it is hosted (SSH host, path, PM2 / Docker / systemd), and how it deploys (e.g. `pnpm build` then `pm2 restart <app>`).
- Which Google account owns the Google Ads account and GTM. Use the browser where the user is signed in; never type passwords, let the user do sign-in / "Confirm it's you".
- Get the user's OK before: accepting GTM Terms for a new account, publishing a GTM container, editing `.env` or rebuilding on the live server, and enabling any campaign.

## 1. Inspect the site (read only)

1. Find the project: `ssh <host>`, then nginx/caddy config, `pm2 list`, or `docker ps`. Note the path, the router (`src/app/(frontend)/layout.tsx` = App Router) and the build/run command.
2. `git status` — if the live tree is dirty (live code != committed), never `git reset/checkout/stash/clean`.
3. Look for what already exists before adding anything:
   - `grep -rn "googletagmanager\|NEXT_PUBLIC_GTM\|NEXT_PUBLIC_GA\|gtag\|dataLayer" src .env.example`
   - `src/components/AnalyticsScripts.tsx`, `src/lib/analytics.ts`, `src/lib/consent.ts`, `src/components/CookieConsent.tsx`, `src/components/TrackedContactLink.tsx`.
   - `.env`: show variable NAMES only, never values.
4. Write down the exact dataLayer event names the site pushes. They differ per site, e.g.:
   - template: `generate_lead`, `phone_call_click`, `whatsapp_click`
   - other builds: `repair_form_submit`, `click_call`, `click_whatsapp`
   GTM triggers must match these names exactly (case sensitive).
5. Confirm the form event fires only on a **successful** submit (after the API response is ok), and that every `tel:` and `wa.me` link calls the tracker (e.g. via `TrackedContactLink` / `WhatsAppAction`), including header, footer, floating and mobile sticky buttons.

## 2. Install GTM in code (if missing)

In this template it already exists. Pattern to follow if a site lacks it:

- `AnalyticsScripts` in the root layout `<head>`:
  1. Consent Mode v2 default script (`strategy="beforeInteractive"`): all of `ad_storage`, `ad_user_data`, `ad_personalization`, `analytics_storage` = `denied` unless a saved choice exists; `wait_for_update: 500`.
  2. GTM loader snippet (`beforeInteractive`) with the container ID.
- `GoogleTagManagerNoScript` (the `ns.html?id=` iframe) as the first child of `<body>`.
- Cookie banner calls `gtag('consent','update', …)` when the visitor accepts.
- Only render in production (`process.env.NODE_ENV === 'production'`) and only when an ID is set.
- Tracking helper: `pushDataLayerEvent({ event, page_path, cta_location, service, link_url, ... })` with an allow-list of params; never push names, phone numbers, emails or message text (PII) into the dataLayer.

Gotchas:
- Remove hard-coded fallback IDs (e.g. `DEFAULT_GTM_ID = 'GTM-…'` copied from another client). A missing env must mean "no tag", not another site's container.
- If GA4 is loaded both directly (`gtag/js?id=G-…`) and as a GA4 tag inside GTM, page views count twice. Pick one: prefer GA4 inside GTM and leave `NEXT_PUBLIC_GA_ID` empty.
- `NEXT_PUBLIC_*` values are baked in at build time: changing them needs a rebuild, not just a restart.

## 3. Optional: GTM ID and head scripts from Payload admin

When the user wants to change tracking without a rebuild, add a "Tracking" tab to the `site-settings` global (`src/globals/SiteSettings.ts`):

```ts
{
  label: 'Tracking',
  fields: [
    { name: 'gtmId', type: 'text',
      admin: { description: 'Google Tag Manager container ID, e.g. GTM-XXXXXXX. Leave empty to use NEXT_PUBLIC_GTM_ID.' },
      validate: (v: string | null | undefined) => !v || /^GTM-[A-Z0-9]+$/.test(v) || 'Must look like GTM-XXXXXXX' },
    { name: 'headScripts', type: 'code', admin: { language: 'html',
      description: 'Extra verified snippets for <head> (e.g. Meta Pixel, site verification). Admin only — runs on every page.' } },
  ],
}
```

- Keep `update` access limited to authenticated admins (it injects script).
- In the layout: `const gtmId = settings.gtmId || process.env.NEXT_PUBLIC_GTM_ID` (fields in an unnamed tab sit at the top level of the global) and pass to `AnalyticsScripts` / `GoogleTagManagerNoScript`.
- Render `headScripts` server-side only when non-empty. It is raw HTML from admins; do not allow it for non-admin roles.
- Run `pnpm generate:types` (and `payload migrate:create` + migrate for Postgres) after changing the global. Make sure the global's revalidate hook busts the layout cache so the new ID shows without a rebuild.

## 4. Google Ads conversion actions

In Google Ads > Goals > Conversions > New > Website > "Add a conversion action manually" (use GTM, not the auto tag). Create one per lead type:

| Action | Category | Count | Notes |
|---|---|---|---|
| `<Service> - Lead Form Submit` | Submit lead form | One | Primary |
| `<Service> - WhatsApp Click` | Contact | One | Primary |
| `<Service> - Phone Click` | Contact | One | Primary |

Copy the conversion ID (`AW-…`) and each label into a private note / project memory, not into the repo.
Old actions that are "Misconfigured" / "No recent conversions" should be set to **Secondary** (or removed) so they do not confuse bidding.

## 5. GTM container

1. tagmanager.google.com: create account + Web container for the domain (user approves Terms).
2. Variables: enable built-ins Page Path, Click URL, Event. Optionally Data Layer Variables for `cta_location`, `service`, `link_url`.
3. Triggers: one **Custom Event** trigger per site event, named after the exact event (e.g. `CE - generate_lead`, `CE - whatsapp_click`, `CE - phone_call_click`).
4. Tags:
   - **Google tag** with the `AW-…` ID (and a GA4 `G-…` ID if GA4 goes through GTM), trigger *Initialization - All Pages*.
   - **Conversion Linker**, All Pages.
   - **Google Ads Conversion Tracking** ×3: conversion ID + label, each on its Custom Event trigger.
   - Optional **GA4 Event** tags with the same event names, then mark them as key events in GA4.
5. Consent: Google tags have built-in consent checks; don't add extra blocking triggers. With Consent Mode v2 denied, Google still gets cookieless pings.
6. Preview (Tag Assistant) on the live URL, click call/WhatsApp, check each tag fires once. Then **Submit → Publish** with a version name.

## 6. Turn it on and deploy

On the server, in the project folder:
1. Back up: `cp .env .env.bak-$(date +%Y%m%d)-gtm`, and `cp -a .next .next.prev-$(date +%Y%m%d)-gtm` (check free disk first).
2. Set `NEXT_PUBLIC_GTM_ID=GTM-…` in `.env` (replace, don't duplicate). Don't print other values.
3. `pnpm build`. On failure: restore `.next` and `.env` from backup, restart, report. Don't hack fixes on a live box.
4. `pm2 restart <app>` (or the site's restart), wait ~10 s.
5. Verify: `curl -s https://<site>/ | grep -o 'GTM-[A-Z0-9]*' | head -1`, HTTP 200, `pm2 logs <app> --lines 20 --nostream` clean.
(If the ID comes from Payload admin instead, just save the setting and check the page source.)

## 7. Test

- Browser DevTools on the live site: accept cookies, then run `window.dataLayer.filter(e => e.event)` after clicking WhatsApp / call; the event must appear once per click.
- Network tab: requests to `googleadservices.com/pagead/conversion/…` or `google.com/ccm/collect` returning 200 after a click.
- Ask the user to submit one **real** test form themselves (don't create fake leads), and check the form event fires only after success.
- Google Ads status goes from "Unverified/Awaiting" to "Recording" in 24–48 h.

## 8. Google Ads campaign follow-ups (tell the user)

- Campaign > Settings > Goals: make sure **Submit lead form** and **Contacts** are both included (Contacts is often not an account-default goal, so WhatsApp/Phone clicks won't count for bidding).
- Set old/broken conversion actions to Secondary.
- Bidding: start with Maximize clicks or Maximize conversions; switch to target CPA only after ~15–30 tracked conversions.
- Add a call asset with the same phone number as the site.

## 9. Save notes

Record (in project memory, not the repo): site path, deploy command, event names, GTM container ID, Ads conversion ID + labels, backup file names, and anything left untested.
