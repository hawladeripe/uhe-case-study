<p align="center">
  <img src="images/logo.png" width="72" alt="UHE logo">
</p>

<h1 align="center">From three helper extensions to one team platform</h1>

<p align="center">
  How I built Chrome tools for a 24/7 guest support team working across Hospitable, Hostaway and Guesty, then merged them into the Unified Helper Extension (UHE).
</p>

<p align="center">
  <b>Case study</b> · Source code is private (built for Castle Host, a short-term rental management company)
</p>

![Team chat inside a guest conversation](images/overview.png)

<sub>All screenshots use test data. Names, guests and properties are fictional.</sub>

---

## The starting point

Castle Host's support team answers guests around the clock for properties managed on three property management systems (PMS): **Hospitable**, **Hostaway** and **Guesty**. Much of the work was repetitive and done by hand:

- Copying guest, property and booking details into Slack to open a ticket or report an issue.
- Searching Slack to find earlier threads about the same guest.
- Rewriting reply drafts so they sound professional and consistent.
- Building guest invoices manually.
- Jumping between the PMS, Slack and other tabs to find basic context, such as the previous or next guest in the same property.

None of the three platforms offered this out of the box, so I started building helper tools inside the inbox itself.

## The journey

| Stage | What I built | Why it mattered |
|---|---|---|
| **1. Hospitable Helper (HHH)**<br>up to version 5.3 | The first extension. One-click Ticket and Report blocks for Slack, a Slack panel that finds every thread about the guest and lets you reply from the inbox, AI summaries of guest messages, invoice requests, previous and next guest links, listing links, a notice board banner and quick emojis. | Turned manual copying and searching into one click. |
| **2. Hostaway Helper**<br>up to version 2.4 | Brought the same toolkit to Hostaway. Added **Improve and Restore** to polish a draft reply in a consistent, warm host tone, and **PDF invoices** generated in the browser. | The team got the same tools on a second platform, plus writing help. |
| **3. Guesty Helper**<br>up to version 2.4 | Ported the toolkit feature for feature, with the same card design, so the three tools felt like one product. Handled Guesty's two different reply editors and adapted quickly to its interface redesign. | One way of working, whatever the PMS. |
| **4. UHE 1.x** | Merged the three extensions into **one**. It detects which PMS is open and switches on the right module. Each PMS stays a separate module, so one can be updated without touching the others. Added a shared notice board that can target selected properties. | One install and one update for the whole team, and easier maintenance. |
| **5. UHE 2.x** | Turned the extension into a **team platform**: accounts created from the HR system, live team chat on every guest, who is viewing or typing, @mentions, pinned notes, activity counts for shift planning, an admin page, version releases, invoice PDFs posted to Slack automatically, and security hardening. | Teammates now share context in the right place and never answer the same guest blindly. |

## What the team uses today

| Area | What it does |
|---|---|
| **One extension, three platforms** | Loads the right toolkit for Hospitable, Hostaway or Guesty automatically. |
| **Daily helpers** | Ticket and Report copy buttons, AI summaries of guest messages, Improve and Restore for drafts, previous and next guest, listing links and a notice board. |
| **Slack tools** | Find the Slack threads about a guest, read and reply to them from the PMS, and post reports to the right channel. |
| **Invoices** | A short form (with refunds and discounts) creates an editable invoice in the company's Google Drive and posts the PDF to Slack. |
| **Team chat per guest** | A small chat pill above the reply box. Notes are shared live with everyone on that guest, saved permanently and never visible to the guest. |
| **@mentions and pinned notes** | Tag a teammate to get their attention. Pin key facts, such as approvals, so they stay on top. |
| **Live presence** | Green dots with "Maya and Leo are viewing" or "Leo is typing…" above the reply box. |
| **Messenger style pop-ups** | New notes pop up near the chat pill. Mentions stay until opened. |
| **Team accounts and admin** | Accounts come from the HR system automatically. Admins manage people, see activity and publish new versions. |

<table>
  <tr>
    <td width="50%"><img src="images/mention-popup.png" alt="Mention pop-up and viewing status"></td>
    <td width="50%"><img src="images/team-chat.png" alt="Team chat with pinned note and @mention picker"></td>
  </tr>
  <tr>
    <td><sub>A teammate mentions you while two others are viewing the same guest.</sub></td>
    <td><sub>Pinned note on top, @mention picker, and "typing" status.</sub></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
  PMS["Hospitable / Hostaway / Guesty<br/>inbox page"] <--> EXT["UHE Chrome extension"]
  EXT -->|sign-in| FN["Sign-in and admin functions<br/>Supabase Edge Functions"]
  EXT -->|notes, presence, counts| DB["Team data and live updates<br/>Supabase Postgres, Auth, Realtime"]
  EXT -->|search, threads, reports, AI| BR["Slack and AI bridge<br/>Cloudflare Workers"]
  EXT -->|invoice request| SL["Slack"]
  HR["HR system"] -->|hourly roster sync| FN
  SL -->|queued request| GS["Invoice builder<br/>Google Apps Script + Drive"]
  GS -->|invoice PDF| BR
  BR -->|posts| SL

  classDef browser fill:#EEF2FF,stroke:#2E54D4,color:#111827
  classDef cloud fill:#F8FAFC,stroke:#94A3B8,color:#111827
  classDef tool fill:#FFFBEB,stroke:#F59E0B,color:#111827
  class PMS,EXT browser
  class FN,DB,BR,GS cloud
  class HR,SL tool
```

- **The extension** works inside each PMS using the teammate's own signed-in session, so there are no paid API add-ons and nothing to set up per person.
- **The database** stores team notes, pins and activity counts (counts only, never guest message text). Live channels carry "viewing" and "typing" signals.
- **The workers** hold the Slack and AI credentials, so the extension never sees them. The AI step tries several providers in order, so a busy day slows down instead of breaking.
- **The invoice builder** fills a Google Sheets template, keeps the editable copy in the company Drive and sends the PDF to Slack.

## Security and privacy by design

- **No secrets in the extension.** Slack, AI and server keys live only on the server side.
- **Row level security** on every table, so a signed-in teammate can read team data but cannot change other people's records.
- **Only active teammates can use the Slack tools.** Every call carries the user's sign-in token, which is checked on the server.
- **Account lockout** after repeated wrong passwords.
- **Automatic offboarding.** When someone leaves the HR system, their access is removed within the hour and their data access stops at once.
- **Guest privacy.** Message counts are stored as numbers only. Internal notes are never shown to guests and old notes are cleaned up automatically.

## Tech stack

| Layer | Tools |
|---|---|
| Extension | Chrome Manifest V3, JavaScript, DOM injection and MutationObserver |
| Data and sign-in | Supabase (PostgreSQL, Row Level Security, Auth, Realtime, Edge Functions in TypeScript, pg_cron) |
| Integrations | Cloudflare Workers (Slack and AI), Slack Web API and Workflow Builder, Google Apps Script, Google Sheets and Drive |
| AI | Multi-provider fallback for draft polishing and message summaries |
| Delivery | GitHub with tagged releases that build the extension package automatically |

## Challenges and what I learned

- **Three platforms, one experience.** Each PMS has its own layout, data and quirks. I kept one shared design and wrote a small adapter per platform, which later made the merge into one extension straightforward.
- **Pages that keep changing.** The PMS interfaces change without notice, for example a new rich text reply box or a full redesign. The adapters recognise old and new layouts, so the tools stay in place without an urgent release.
- **Real-time without noise.** Presence and typing go through lightweight live channels, while notes are saved to the database. This keeps the chat instant and the history reliable.
- **Security on a free tier.** A built-in sign-in lockout feature was paid only, so sign-in goes through a small server function that counts failed attempts instead.
- **Rolling out safely.** Server changes were made backward compatible first, so nobody lost tools mid-shift while the team updated.
- **Working with non-technical users.** Plain labels, one simple sign-in and very little setup kept adoption easy.

## My role

Product owner and developer, from the first Hospitable helper to the unified platform. I worked with the support team to find what slowed them down, designed the user experience and the system architecture, built and tested every part, and managed each rollout. I used AI-assisted development (Claude) throughout to move faster.

---

<sub>This repository is a case study only. The source code and configuration are private to Castle Host. Screenshots were made with test data.</sub>
