# Google Sheets Phone Finder — Tomba add-on

> Find direct phone numbers from emails, domains or LinkedIn URLs inside Google Sheets. The **Phone Finder** of the official [Tomba add-on](https://tomba.io/sheets) enriches your rows with verified phone numbers — type, carrier, country and source — straight in the spreadsheet.

[![Google Workspace Marketplace](https://img.shields.io/badge/Google%20Workspace-Marketplace-34A853?logo=google&logoColor=white)](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841)
[![Tomba for Sheets](https://img.shields.io/badge/Tomba-Google%20Sheets-1853db?logo=googlesheets&logoColor=white)](https://tomba.io/sheets)
[![License: MIT](https://img.shields.io/badge/License-MIT-1853db.svg)](LICENSE)

![Google Sheets Phone Finder — Tomba add-on](docs/social-preview.png)

> 📞 **Phone data is a paid feature.** Account creation is free, but Phone Finder results require a Tomba plan that includes phone credits — see [pricing](https://tomba.io/pricing).

## Why

Email isn't always enough — sometimes you need to call. Point the Phone Finder tab at your email, domain or LinkedIn column and Tomba writes back direct phone numbers with type, carrier and the public source for each.

## ✨ Features

- **Email / domain / LinkedIn → phone** — find direct numbers from the contact data you already have.
- **Number type** — mobile, direct-dial or HQ, written per row.
- **Carrier & country** — carrier identification plus country and region.
- **Multiple formats** — E.164, local and international formats ready for any dialer or CRM.
- **Source URL** — the public page each number was found on, for auditability.

## 🆓 Free to get started

The Tomba add-on is **free to install** from the Google Workspace Marketplace, and a free Tomba account includes **25 searches + 50 verifications per month** — **no credit card required**.

1. Install the add-on from the **[Google Workspace Marketplace](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841)**.
2. Create a free account at **[https://app.tomba.io](https://app.tomba.io/auth/register)** — no card needed.
3. Copy your **API Key** from the dashboard into the add-on settings.

## 🔌 Install the Tomba add-on

Two ways:

- **From the Marketplace:** [https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841) → **Install**.
- **From Google Sheets:** open any sheet → **Extensions → Add-ons → Get add-ons**, search **Tomba**, and install.

> Product page: **[https://tomba.io/sheets](https://tomba.io/sheets)** · Help center: **[https://help.tomba.io/en/extensions/google-sheets-add-on/](https://help.tomba.io/en/extensions/google-sheets-add-on/)**

## 🔑 Connect your Tomba account

Open **Extensions → Tomba → Open**, paste your **API Key** from the [dashboard](https://app.tomba.io), and you're connected. The add-on stores it securely per spreadsheet.

## 🧩 Use Phone Finder in Google Sheets

1. Open **Extensions → Tomba → Open**, then go to the **Phone Finder** tab.
2. Select the column with your **email**, **domain** or **LinkedIn URL**.
3. Click **Find phones** — number, type, carrier and format fill new columns.

## 📤 Columns you get back

| Field | Description |
|-------|-------------|
| `phone_number` | the discovered phone number |
| `type` | mobile / direct-dial / HQ |
| `carrier / country` | carrier + country |
| `e164 / international / local` | format variants |
| `source` | public URL the number was found on |

## 📷 Screenshots

See the **Phone Finder** tab in action in the [Tomba Google Sheets add-on help center](https://help.tomba.io/en/extensions/google-sheets-add-on/).

## 🔗 Links

- 🟩 Google Workspace Marketplace — [https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841)
- 📊 Tomba for Google Sheets — [https://tomba.io/sheets](https://tomba.io/sheets)
- 📖 Add-on help center — [https://help.tomba.io/en/extensions/google-sheets-add-on/](https://help.tomba.io/en/extensions/google-sheets-add-on/)
- 📚 Tomba API docs — [https://docs.tomba.io](https://docs.tomba.io)
- 💳 Pricing — [https://tomba.io/pricing](https://tomba.io/pricing)
- 🆓 Get a free API key — [https://app.tomba.io/auth/register](https://app.tomba.io/auth/register)
- 🌐 Tomba — [https://tomba.io](https://tomba.io)

<!-- keywords: google sheets phone finder, find phone numbers google sheets, phone enrichment spreadsheet, b2b phone lookup sheets, tomba google sheets -->

## License

[MIT](LICENSE) © [Tomba Technology Web Service LLP](https://tomba.io)
