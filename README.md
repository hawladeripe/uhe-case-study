<p align="center">
  <img src="images/logo.png" width="72" alt="UHE logo">
</p>

<h1 align="center">Unified Helper Extension (UHE)</h1>

<p align="center">
  One Chrome extension that brings three vacation rental inboxes, a live team chat and Slack together for a 24/7 guest support team.
</p>

<p align="center">
  <b>Case study</b> · Source code is private (built for Castle Host, a short-term rental management company)
</p>

![Team chat inside a guest conversation](images/overview.png)

<sub>All screenshots use test data. Names, guests and properties are fictional.</sub>

---

## The problem

Castle Host's support team answers guests around the clock across three property management systems (PMS): **Guesty**, **Hospitable** and **Hostaway**. Each platform had its own separate helper extension, and the daily work had gaps:

- Three extensions to install, update and support, each with different buttons and habits.
- No way for teammates to leave internal notes on a guest conversation, so context lived in scattered Slack threads.
- Two people could reply to the same guest at the same time without knowing it.
- Invoices for guests were built by hand and shared as links that had to be downloaded and checked.
- No shared sign-in, so there was no way to give or remove access when people joined or left.

## The solution

I designed and delivered **UHE**, a single Chrome extension that detects which PMS is open and switches on the right tools, plus a small set of cloud services behind it.

| Area | What it does |
|---|---|
| **One extension, three platforms** | Loads the matching toolkit for Guesty, Hospitable or Hostaway automatically. One install, one update. |
| **Team chat per guest** | A small chat pill above the reply box. Notes are shared live with everyone on that guest, saved permanently and never visible to the guest. |
| **@mentions and pinned notes** | Tag a teammate to get their attention. Pin key facts (approvals, access details) so they stay on top. |
| **Live presence** | Green dots and "Maya and Leo are viewing" or "Leo is typing…" above the reply box, so two people never answer the same guest blindly. |
| **Messenger style pop-ups** | New notes pop up near the chat pill. Mentions stay until opened. |
| **Slack tools** | Find the Slack threads about a guest, read and reply to them from the PMS, and post reports to the right channel. |
| **Invoice requests** | A short form (with refunds and discounts) creates an editable invoice in the company's Google Drive and posts the PDF to Slack automatically. |
| **Team accounts** | Accounts are created from the HR system automatically, and access is removed when someone leaves. |
| **Admin page and releases** | Admins manage people, see activity, and publish new versions that the team is told about. |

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
  PMS["Guesty / Hospitable / Hostaway<br/>inbox page"] <--> EXT["UHE Chrome extension"]
  EXT -->|sign-in| FN["Sign-in and admin functions<br/>Supabase Edge Functions"]
  EXT -->|notes, presence, counts| DB["Team data and live updates<br/>Supabase Postgres, Auth, Realtime"]
  EXT -->|search, threads, reports| BR["Slack bridge<br/>Cloudflare Worker"]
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

- **The extension** reads only what it needs from the PMS page, adds its tools next to the existing UI, and adapts when a PMS changes its layout.
- **The database** stores team notes, pins and activity counts (counts only, never guest message text). Live channels carry "viewing" and "typing" signals.
- **The Slack bridge** is the only part that holds Slack credentials. The extension never sees them.
- **The invoice builder** fills a Google Sheets template, keeps the editable copy in the company Drive and sends the PDF to Slack.

## Security and privacy by design

- **No secrets in the extension.** Slack and server keys live only on the server side.
- **Row level security** on every table, so a signed-in teammate can read team data but cannot change other people's records.
- **Only active teammates can use the Slack bridge.** Every call carries the user's sign-in token, which is checked on the server.
- **Account lockout** after repeated wrong passwords.
- **Automatic offboarding.** When someone leaves the HR system, their access is removed within the hour and their data access stops at once.
- **Guest privacy.** Message counts are stored as numbers only. Internal notes are never shown to guests and old notes are cleaned up automatically.

## Tech stack

| Layer | Tools |
|---|---|
| Extension | Chrome Manifest V3, JavaScript, DOM injection and MutationObserver |
| Data and sign-in | Supabase (PostgreSQL, Row Level Security, Auth, Realtime, Edge Functions in TypeScript, pg_cron) |
| Integrations | Cloudflare Workers, Slack Web API and Workflow Builder, Google Apps Script, Google Sheets and Drive |
| Delivery | GitHub with tagged releases that build the extension package automatically |

## Challenges and what I learned

- **Pages that keep changing.** One PMS switched its reply box to a rich text editor, and another shows a stand-in box until it is clicked. I wrote small adapters per platform that recognise both forms, so the tools stay in place without a release.
- **Real-time without noise.** Presence and typing go through lightweight live channels, while notes are saved to the database. This keeps the chat instant and the history reliable.
- **Security on a free tier.** The built-in sign-in lockout hook was a paid feature, so sign-in goes through a small server function that counts failed attempts instead.
- **Rolling out safely.** Server changes were made backward compatible first, so nobody lost tools mid-shift while the team updated.
- **Working with non-technical users.** Plain labels, one simple sign-in and very little setup kept adoption easy.

## My role

Product owner and developer. I defined the requirements with the support team, designed the user experience and the system architecture, built and tested every part, and managed the rollout. I used AI-assisted development (Claude) throughout to move faster.

---

<sub>This repository is a case study only. The source code and configuration are private to Castle Host. Screenshots were made with test data.</sub>
