---
title: 'CreditPilot - China Customs AEO & Enterprise Credit Checker'
image: /uploads/illustrations/cuate/credit-pilot-showcase.png
date: 2026-11-27 00:00:00
tags: ["GitHub", "Chrome Extension", "AEO", "Trade Compliance", "TypeScript", "React"]
description: "CreditPilot is an open-source Chrome and Edge side-panel extension that automates recurring supplier checks across China Customs (including AEO status) and Credit China with CSV export."
summary: "Automate recurring Chinese supplier and logistics partner compliance checks across China Customs and Credit China from one browser side panel, with AEO badge recognition, local-first storage, and CSV export."
seo:
  title: "CreditPilot: China Customs AEO & Credit Checker | BlazorStudio"
  description: "Open-source Chrome and Edge extension for trade compliance and procurement teams to batch-check China Customs AEO status, penalties, and Credit China records with CSV export."
slug: "credit-pilot-china-customs-aeo-credit-checker"
---

{{< brick_title >}}
{{< button "View on GitHub" "https://github.com/neozhu/credit-pilot" >}}
{{< /brick_title >}}

If you buy from, ship through, or clear goods with Chinese companies, you know the routine: open the **China Customs enterprise credit portal**, type a company name, solve a CAPTCHA, read the record, then open **Credit China** and do it all over again. Multiply that by dozens of suppliers, customs brokers, and logistics providers, and by every review cycle.

**CreditPilot** is an open-source browser extension for **Chrome and Microsoft Edge** that turns this chore into a repeatable workflow. Save a company list once, run lookups in batches or one company at a time, and read everything in a single side panel—including the company's **AEO (Authorized Economic Operator) category** from China Customs.

![CreditPilot side panel beside an official company record on the China Customs portal](/uploads/photos/credit-pilot/side-panel-overview.png)

*The China Customs portal shows the official company record. The CreditPilot side panel shows the saved company list and lookup results.*

## Why teams use CreditPilot

- **Faster supplier onboarding.** Run a single-company lookup and confirm the Customs category and any published records before you complete your internal review.
- **Recurring partner reviews.** Keep one reusable company list for suppliers, customs brokers, and logistics providers, and re-check them on both portals whenever you need to. **Reset** clears results and progress but keeps the list.
- **Audit-ready reporting.** Export the latest results to CSV for spreadsheet review and internal tracking.
- **Local-first and transparent.** The company list and check state live in local extension storage. Every lookup runs against the official websites in browser tabs you can see and inspect.

## What you can check

| Source | Fields in the side panel |
| --- | --- |
| [China Customs enterprise credit portal](https://credit.customs.gov.cn/) | Customs qualification summary, company type, administrative penalty records, and entries in the abnormal credit information list |
| [Credit China](https://www.creditchina.gov.cn/) | Counts for serious dishonesty and abnormal business operations |

## Check AEO status on China Customs

An Authorized Economic Operator (AEO) is a business in the international supply chain that a customs administration has approved under its AEO program. The program supports supply chain security and gives qualifying businesses access to customs facilitation measures. See the [World Customs Organization AEO overview](https://aeo.wcoomd.org/about).

In China, General Administration of Customs Order No. 282 recognizes both **advanced certified enterprises** and **certified enterprises** as AEOs, effective April 1, 2026 ([China Customs Order No. 282, Article 8](https://www.mofcom.gov.cn/zcfb/zgdwjjmywg/art/2026/art_d69ba97af14347fcae4072292b54eb7e.html)).

After a Customs lookup, read the **Company type** (`企业类型`) column in CreditPilot. The extension displays the corresponding category when it recognizes the badge on the official company record.

| Badge on the Customs record | Company type in CreditPilot | English name |
| --- | --- | --- |
| ![Red badge for an advanced certified enterprise](/uploads/photos/credit-pilot/sub3-creditlvl-0.png) | 高级认证企业 | Advanced certified enterprise |
| ![Green badge for a certified enterprise](/uploads/photos/credit-pilot/sub3-creditlvl-1.png) | 认证企业 | Certified enterprise |

Use the exact registered Chinese company name, and confirm the category on the official record before making a decision that depends on AEO status. If the panel shows a dash, review the official record for the classification. If the portal ever changes its badge images, update the badge mappings on the extension's **Options** page. For certification applications and standards, refer to the official announcements: [China Customs public portal](https://credit.customs.gov.cn/) · [Certification standards, Announcement No. 34 of 2026](https://www.tid.gov.hk/en/tradecircular/files/2026/ci3922026a.pdf).

## How it works

![CreditPilot architecture showing how the side panel starts checks, the service worker manages both official portal tabs, and results reach local storage and CSV](/uploads/illustrations/creditpilot-architecture-en.svg)

The side panel starts a check. The extension's service worker opens or reuses an official portal tab, a content script fills in the company name and reads the available fields, and the results are saved to local extension storage. The side panel then displays them and can export a CSV.

**CAPTCHAs stay in your hands.** The default workflow uses manual CAPTCHA entry: if the site prompts for one, you complete and submit it on the official site while CreditPilot waits in the open tab. If you enable the optional Customs CAPTCHA recognition, the extension sends the challenge image to the configured service—you still submit the search on the official website.

## Run a company check

The side panel uses Chinese labels. The steps below show the English action and the corresponding label.

1. Enter the full registered company name and click **Add** (`添加`). Use **Delete** (`删除`) to remove entries you do not need.
2. Click **Check Customs** (`查海关`) to process the saved list. CreditPilot opens or reuses an official browser tab, fills the company name, and reads the available fields. Use **Customs** (`海关`) beside a company to check only that row.
3. If the site prompts for a CAPTCHA, complete the prompt and submit it on the official site. Keep the tab open so CreditPilot can continue.
4. Click **Check Credit China** (`查信用中国`) to add Credit China results to the same table. Use **Credit** (`信用`) beside a company for a single lookup.
5. Review the results and click **Export CSV** (`导出 CSV`) when you need a copy. Use **Stop** (`停止`) to end an active run. When you are ready for a fresh check, **Reset** (`重置`) clears results and progress and keeps the company list.

## Read and export results

**Pass** (`通过`) means both site checks passed, the Customs qualification field loaded, and all four tracked risk counts were zero. Follow up on warnings and unresolved fields on the source site before relying on the results. Portal changes, network failures, and incomplete pages can leave results unresolved, so check the official record for decisions that depend on current information.

The CSV contains seven columns in this order:

1. Company name
2. Customs qualification
3. Administrative penalties
4. Abnormal credit records
5. Serious dishonesty
6. Abnormal business operations
7. Result

> [!NOTE]
> For an AEO review file, record the **Company type** and the lookup date separately. The CSV omits both fields.

## Install CreditPilot

You need Chrome or Microsoft Edge, [Node.js](https://nodejs.org/), and [pnpm](https://pnpm.io/). From the repository root, run `pnpm install`, then build for your browser.

| Browser | Build command | Folder to load |
| --- | --- | --- |
| Chrome | `pnpm build` | `.output/chrome-mv3` |
| Microsoft Edge | `pnpm build:edge` | `.output/edge-mv3` |

1. Open `chrome://extensions/` in Chrome or `edge://extensions/` in Edge.
2. Enable **Developer mode** and choose **Load unpacked**.
3. Select the build folder for your browser.
4. Click the **CreditPilot** icon in the browser toolbar to open the side panel.

## Technology stack

CreditPilot is built with **WXT**, **React**, **TypeScript**, **Chrome Manifest V3**, and **Vitest**.

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start the Chrome development build. |
| `pnpm dev:edge` | Start the Microsoft Edge development build. |
| `pnpm compile` | Check TypeScript types. |
| `pnpm test` | Run the test suite. |
| `pnpm zip` | Package the Chrome build as a ZIP file. |

## Open source

CreditPilot is released under the MIT License. If it saves your compliance, procurement, or logistics team a few hours a month, give the project a star, try it on your own supplier list, or contribute on GitHub: [github.com/neozhu/credit-pilot](https://github.com/neozhu/credit-pilot).
