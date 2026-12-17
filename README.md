<p align="center">
  <img src="docs/readme/keesa-hero.svg" alt="Keesa. Personal finance for the Maldives. An illustrated ledger against an island horizon." width="100%">
</p>

<p align="center">
  <img src="docs/readme/keesa-badges.svg" alt="Native Android · Kotlin and Compose · MVR and USD" width="530">
</p>

<p align="center">
  <a href="https://github.com/solah438-hub/Keesa/releases/download/v2.49.0-pilot/Keesa-2.49.0-Lagoon-Soundings-pilot.apk"><img alt="Download Keesa 2.49.0 APK" src="https://img.shields.io/badge/Download_APK-2.49.0-17655D?style=for-the-badge&logo=android&logoColor=white&labelColor=103A40"></a>
  <a href="https://github.com/solah438-hub/Keesa/releases/tag/v2.49.0-pilot"><img alt="Read the pilot release notes" src="https://img.shields.io/badge/Pilot-Lagoon_Soundings-F1C788?style=for-the-badge&labelColor=103A40"></a>
</p>

<p align="center">
  <a href="#inside-keesa">Explore</a>　·　<a href="#install-a-pilot">Installation</a>　·　<a href="#where-the-data-lives">Privacy</a>　·　<a href="#development-tracker">Development &amp; feedback</a>
</p>

## Inside Keesa

**How much can I spend today?** Keesa starts with your bank accounts and cash wallets, sets aside the money reserved for goals, and shows what's available in MVR and USD. Open a payment to see its receipt, follow a category back to the original purchases, or check what you and a partner have set aside together.

| 🐚 Personal | 🪢 Together | 🧭 Roam |
| :--- | :--- | :--- |
| Keep an everyday ledger on your phone. Set budgets, reserve savings and reconcile payments. | Plan with a partner in a separate shared workspace. Keep private accounts and records to yourself. | Move travel money into Journey wallets, exchange currencies and track what comes home. |
| [Everyday tools](#everyday-tools) | [Shared finances](#keesa-together) | [Journey guide](#keesa-roam) |

### Lagoon Soundings  ·  2.49.0

**Settings → Backups & data → Financial statement → Check Personal ledger**

Review account links, refunds, split totals and local receipt files. Expand an account to trace its opening balance through transfers, corrections and payments. Enter a posted bank balance to see the difference. The comparison stays on your device and closes without creating a transaction.

#### Previously in Reef Watch  ·  2.48.0

Reef Watch adds pre-release checks for onboarding, agreement controls and Ledger date filters. It also compares data before and after an upgrade and measures launch and theme rendering on test devices. These checks run during development. No new permissions or setup are required.

#### Previously in Safe Anchorage  ·  2.47.0

> **Check your backup**　Open Settings → Backups & data → Encrypted vault backup. Keesa reads back the encrypted file when the storage provider allows it.
>
> **Review before replacing**　Choose Check or restore to inspect the included counts. Close the preview to leave your records untouched.
>
> **Recover Personal records**　Save a separate current copy first. Continuing requires the current Keesa PIN. Reviews expire after five minutes and the file is checked again before replacement.

#### Also in Connected Shores  ·  2.46.0

> **Review bank alerts**　Separate ready alerts from messages that still need attention. Check the selected group before dismissing alerts.
>
> **Check shared changes**　Open Together → Sync & conflicts to see what’s pending, review conflicting edits and retry a sync.
>
> **Plan the next seven days**　See upcoming payments and target dates in Friends & Family and Goal Vaults. Find partially repaid loans or completed goals still holding funds.
>
> **Look back**　Compare the last 7 or 30 days in Spending Compass with the preceding window.

#### Also in Island Canvas  ·  2.45.0

> **From the reef to the workshop**　All 16 Living Themes have refreshed illustrations. Look for the sails on Dhoani, cowries at the water’s edge on Boli and a lagoon framed by Palm Canopy.
>
> **Explore the collection**　Open Settings → Keesa Personalization Studio → Appearance & Themes. Preview a Living Theme and choose whether the illustration moves.
>
> **Keep your setup**　Existing illustrations update in place. Your saved motion settings, Signature Themes, solid backgrounds and uploaded photos stay as selected.

#### Also in Clear Passage  ·  2.44.0

> **Find a payment**　Tap the magnifying glass on Home. Combine a title with an account, category or beneficiary name. Archived results carry a label.
>
> **Find a feature**　Search for a page, setting or FAQ guide. Personal and Together stay separate, and All labels each record by owner.
>
> **Open Ledger actions**　Tap the three dots on an avatar. Tap the title to see the transaction itself.

#### Also in Steady Currents  ·  2.43.0

> **Follow an update**　Watch for a wave while Keesa checks or verifies the release. The percentage measures downloaded bytes. When Android requests confirmation, follow the installer prompt.
>
> **Living Themes**　The wallpaper and card clocks carry fractional frame time forward on high-refresh screens. Palm Canopy reuses its leaf artwork.
>
> **Spending Compass**　Report preparation focuses on the dates you’re comparing and the current budget month.

#### Also in Harbour Guard  ·  2.42.3

> **Before you delete**　Review the entries and verify with your PIN or biometrics. A change of search, type or date clears the selection.
>
> **When money comes back**　Log a refund from Active or Archived. Keesa checks for an existing reversal, including one in Trash.
>
> **When the numbers differ**　Spending Compass shows how much of the original payment counted toward a category. The financial statement separates refunds and repayment principal.

### Everyday tools

<details>
<summary><strong>Accounts, payments, receipts & the Financial Ledger</strong></summary>

- **Bank accounts and wallets.** Open an account’s balance from Home, choose MVR-only or combined MVR + USD for the main spendable amount, and set a custom conversion rate. Historical transactions retain their recorded rate.
- **Income, expenses, and transfers.** Move money between your own accounts without counting it as income or spending. For cross-currency transfers, record the actual amounts sent and received and keep the resulting exchange rate.
- **Top Up and Adjust Balance.** Distinguish new income from funds you already held. Reconcile an account to its actual balance with a dated correction and a reason, preserving the original ledger and keeping the correction out of income and spending reports.
- **Receipts and beneficiaries.** Attach receipt images, split a purchase across categories, and view the income and expenses linked to each beneficiary. Record income from a beneficiary directly into one of your accounts.
- **MIB bank slips.** Import an image or PDF, take a photo, or share a slip from another Android app. Confirm the source account and payment details. Keesa keeps the original slip on the importing device and checks matching Favara SMS references.
- **Backdated entries.** Select the actual transaction date and approve each past-date save explicitly. Unchanged old edits retain their timestamp, and draft approval is never reused.
- **Beneficiary histories.** Copy an unmasked account number, inspect familiar ledger rows and open payment details over the same profile. Gross income and expense totals retain MVR/USD separately, excluding transfers and principal.
- **Ledger housekeeping.** Archive entries to hide them from the active ledger while retaining their financial effect. Trash and refund actions are available for eligible transactions.

</details>

<details>
<summary><strong>Bank SMS, BML notifications and private review</strong></summary>

With permission, Keesa parses supported bank SMS and BML Banking / BML Mobile Funds Received and Favara Funds Sent notifications on the device. Notification access is optional and explained separately. Choose automatic posting or review alerts yourself, individually or in bulk. New alerts are the default, with an optional scan from a date you select. You can choose a default account and whether bank-account matching takes priority. An outgoing transfer can debit its source while the destination remains pending, then be completed from the ledger.

</details>

<details>
<summary><strong>Budgeting, Goal Vaults, bills & Spending Compass</strong></summary>

| Feature | What you can do |
| :--- | :--- |
| **Budgets and spending envelopes** | Set monthly limits by category, track what you’ve used, and see what’s left. Split receipts count toward the categories you assigned. |
| **Goal Vaults** | Account-backed reservations with contribution/withdrawal history, a dashboard, categories, priorities, target dates, images, optional schedules and lifecycle controls. Personal or shared ownership keeps spendable money separate. Allocate salary toward goals, envelopes, or other accounts. |
| **Subscriptions and commitments** | View upcoming payments in a calendar or list, check daily agendas and payment status, and log subscription renewals when you pay. |
| **Loans and financing** | Track facilities, due dates, linked debit accounts, and repayments. Use conventional APR or Murabaha calculations when setting up a facility and maintain the outstanding balance manually. |
| **Spending Compass** | Overview, Analytics, Budgets and Insights; selected dates, MVR/USD/combined spending, ranked categories and daily/weekly/monthly trends. Monthly category limits keep their MVR basis. Open supporting transactions; Personal and Together analytics stay separate. |
| **Optional notifications** | Get on-device alerts for budget thresholds, upcoming subscriptions, unusual spending, and goal milestones. Unusual-spending alerts use your local history when enough is available. |
| **Official Keesa messages** | Opt in to announcements, maintenance, app updates, security and information. Contextual in-app messages and their Analytics setting have separate consent. |

</details>

<details>
<summary><strong>Friends, family, companies & everyday payments</strong></summary>

- **Interest-free lending and borrowing.** Enable the optional Friends & Family Home card to record new money lent or borrowed, follow amounts owed in both directions and log partial repayments. Personal and Together journals keep separate accounts and native currencies. Principal moves cash without inflating income or spending; reviewed links reuse an existing bank-imported payment instead of recording it twice. Optional beneficiary-profile summaries open the filtered journal and stay hidden when no history exists.
- **Companies & Services.** Keep regular providers separate from personal contacts. Browse 184 editable templates across Maldivian services, digital subscriptions and Hosting & Developer Services. Logos are bundled locally; adding a provider creates no payment or subscription. Favara, STELCO and MWSC are added once as private starter beneficiaries with configurable matching rules; existing matches and disabled choices are preserved.
- **Review existing beneficiary tags.** Preview unassigned Personal ledger matches, including archives, and approve individual or selected matches. Existing recipients and financial values are preserved.
- **Faster transaction assembly.** Search beneficiaries as you type a Title / Payee and select the intended recipient. Cautious auto-tagging leaves competing matches for review.
- **Private import receipts.** Optional Android notifications confirm automatically saved bank alerts. Generic summaries are the default; a tap opens the specific private record after unlock. Payment details are a separate opt-in.
- **Profile-aware transaction images.** Choose your profile or account/currency for the outgoing header, retain the actual sender/receiver direction and review privacy fields before sharing. Existing explicit identity exclusions remain respected.

Both Together partners should update before using shared borrowing. Shared money movements require an online confirmation; the journal offers recovery or cancellation when a result is interrupted.

</details>

### Keesa Together

Keep your private finances and a two-person household workspace in one app. Switch between **Personal**, **Together**, and **All**. The combined view labels private and shared items and lets you filter by space.

- **Set up a workspace.** Sign in with an administrator-provided account. Use a password-reset link to choose your password and verify your email if requested. Create a workspace and generate an expiring invite code, or join your partner using their code. The inviting partner confirms the request. Public account sign-up is not available in Keesa.
- **Manage household finances.** Use shared accounts, transactions, beneficiaries, budgets, envelopes, Goal Vaults, subscriptions, a commitments calendar, loans, and spending reports. Either partner can add shared accounts after setup. Partner updates arrive while the app is in the foreground.
- **Share deliberately.** Publish a balance-neutral reference from a private transaction while keeping the original in your Personal ledger. A Personal-to-Together transfer instead moves money into a shared account and shows your partner the contributor, received amount, currency, and date. Your personal account details and private notes stay private. SMS transactions start in Personal.
- **Return to Personal.** Both partners must approve permanent workspace deletion when two people are connected. Once deletion is confirmed, Keesa returns to Personal and keeps your private records and email sign-in.

### Keesa Roam

Open a Journey to give Home and Ledger a travel view. The **airplane** opens Journey actions, while **+** keeps your regular transactions within reach.

<details>
<summary><strong>Plan a trip, fund a USD wallet and manage foreign currency</strong></summary>

Open **Settings → Keesa Roam → Open Journeys** from Personal or Together. You can also enable the Roam card in Dashboard Layout. Tap a Journey card for swipeable balances, a wallet carousel, Trip pulse and recent activity. The Ledger tab follows the selected Journey. Use the **airplane button** for trip actions and the **plus button** for regular Income, Expense and Transfer. Choose **Exit Journey** to return to your regular dashboard and ledger. Start and pause live in **Manage Journey**.

| Feature | What you can do |
| :--- | :--- |
| **Set up a trip** | Choose a country and reporting currency, add destinations, set optional dates and customize trip categories. Set budgets and make planning edits while paused. |
| **Fund and exchange travel cash** | Start with a USD wallet and add destination-currency wallets. Use **Transfer USD to Journey** to record funding from a USD account or wallet in the same space. Record exchanges using actual amounts, the booked rate and any separate fee. |
| **Journey Ledger** | Browse dated trip activity, search and filter by movement type, and open linked bank entries when available. Reconcile funding, returns and exchanges against the recorded wallet movements. |
| **Track the trip** | Trip pulse shows the remaining budget, planned days, a daily allowance and wallets that may be running low based on recent purchases. Record receipts and see spending by day, destination or category. |
| **Plan and share expenses** | Track estimates, prepaid bookings and refundable deposits. Link eligible bank entries to avoid a duplicate debit. Split purchases, record short-term lending and export a Journey statement. |
| **Review and complete** | Check cash to carry forward, unpaid loans and deposits. Retain leftover currencies and choose whether outstanding loans should be repaid in a different currency at a reviewed rate. |
| **Together readiness and history** | See whether shared Roam is waiting for partner setup, sync or confirmation. Review who made confirmed changes and when. Both partners should update and open Roam in Together. |

Delete an empty Journey or archive one with financial history. Travel cash stays part of total wealth and separate from everyday spendable funds. Keesa records movements that you carry out separately with your bank or exchange provider.

</details>

### Make it yours

<details>
<summary><strong>App lock, backups, and appearance</strong></summary>

- **App lock.** Set a local PIN, configure inactivity locking, and enable fingerprint unlock on supported devices. The Danger Zone offers a separate PIN-confirmed option to clear this device’s Keesa data.
- **Backup and portability.** Export or import ledger data using CSV and JSON, export a readable statement, or restore a passphrase-encrypted vault. Personal vaults include available Journey receipts up to 24 MB. Other receipt files and device preferences remain separate. Together recovers supported shared records through sync; its receipt files stay on the importing device.
- **Keesa Living Themes.** Choose Maldivian heritage palettes with three authored colors, static or animated illustrations and optional coordinated card artwork. Preview and apply wallpaper and panel effects through Personalization Studio.
- **Keesa Signature Themes.** Preview Nocturne, Verdelune and Obsidian, or build a local theme with separate light and dark palettes and a static material finish. Save a theme independently and apply it to Personal, Together or All. Your previous look remains available.
- **Personalization controls.** Choose light, dark or system appearance, custom backgrounds, per-space icon collections, Home card order, Haptic Studio, Motion Preferences and Navigation Studio. Settings search finds controls inside nested categories.
- **Palm Canopy.** A sixteenth botanical tritone theme pairs original coconut-palm artwork with static or living wallpaper and optional continuous card shadows. Preview three intensity and three lighting choices; wallpaper/shadow animation stay independent and respect Motion/accessibility limits.
- **Guided setup and help.** Onboarding offers optional camera/gallery portraits and theme, matching wallpaper, motion and card-design previews before Apply. Help & FAQ in Settings explains complex financial and sharing flows. The optional expandable Spending Compass Home card starts off until enabled.
- **Private identity and shareable records.** Set a device-local profile photo, then choose whether transaction images include it or your name. Review sender/receiver details and optional fields before saving or sharing a plain, craft-decorated or illustrated static image. Portraits are not uploaded to Together.

</details>

## Install a pilot

1. **Already using Keesa?** Open **Settings → About Keesa → Check for updates**. Both Together partners should update for consistent refund handling.
2. **Installing manually?** [Download the signed Android APK](https://github.com/solah438-hub/Keesa/releases/download/v2.49.0-pilot/Keesa-2.49.0-Lagoon-Soundings-pilot.apk) and follow Android’s prompts. Install over the existing app. Keep your current installation and its data in place.
3. **After installation** open **What's New** for the full changelog. For step-by-step instructions, visit **Settings → Help & FAQ**.

<details>
<summary><strong>How update checks and APK verification work</strong></summary>

Keesa checks the public GitHub pilot channel about once a day, with a manual **Check for updates** action in **Settings → About Keesa**. See the version and release notes before downloading, follow download progress, and install through Android’s confirmation screen. Downloads are checked against their published SHA-256, package, version, and the installed signing certificate. Updates are optional. Dismissible reminders are spaced at least 24 hours apart and end when Keesa is up to date or the reminder sequence finishes.

The first updater-enabled build needs to be installed manually over the existing app. Android may ask you to allow Keesa to install unknown apps before a later update.

</details>

## Where the data lives

```mermaid
flowchart LR
    Phone["Keesa on Android"] --> Personal["Personal ledger"]
    Personal --> Room["Room storage on your device"]
    Phone -. "Optional shared workspace" .-> Together["Keesa Together"]
    Together --> Shared["Separate shared records in Firestore"]
```

> [!NOTE]
> Keesa Together is optional. This repository distributes pilot APKs and update manifests. Application source, Firebase configuration, and build tools are maintained locally.

## Development tracker

The [Keesa development tracker](https://keesa.ct.ws/) is the public home for project updates, releases, and community feedback.

<p align="center">
  <a href="https://keesa.ct.ws/"><img src="docs/readme/tracker-website.svg" width="192" height="40" alt="Development website"></a>
  <a href="https://keesa.ct.ws/changelog.php"><img src="docs/readme/tracker-changelog.svg" width="192" height="40" alt="Detailed changelogs"></a>
  <a href="https://keesa.ct.ws/roadmap.php"><img src="docs/readme/tracker-roadmap.svg" width="192" height="40" alt="Roadmap"></a>
</p>

<p align="center">
  <a href="https://keesa.ct.ws/downloads.php"><img src="docs/readme/tracker-downloads.svg" width="192" height="40" alt="Build releases"></a>
  <a href="https://keesa.ct.ws/ideas.php"><img src="docs/readme/tracker-ideas.svg" width="192" height="40" alt="Idea Board"></a>
  <a href="https://keesa.ct.ws/requests.php"><img src="docs/readme/tracker-requests.svg" width="192" height="40" alt="Request a feature"></a>
</p>

---

<p align="center"><sub>Created by Ahmed Solah　·　Built for the Maldives　·　<a href="https://github.com/solah438-hub/Keesa/releases">All pilot releases</a></sub></p>
