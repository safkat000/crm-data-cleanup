# 🧼 CRM Data Clean Up Workflow (n8n & JavaScript)

An automated data cleansing, standardization, and normalization pipeline built in [n8n](https://n8n.io/). This workflow connects to a **Google Sheets CRM dataset**, extracts records, executes a robust JavaScript cleaning engine, and automatically updates the standardized records back in the sheet.

It is designed to solve common CRM database issues: malformed phone numbers, typo-ridden email domains, inconsistent capitalization, incorrect date formats, and irregular status tags.

---

## 📸 Project Showcase

### The n8n Workflow
The pipeline runs sequentially: Triggering manually, fetching Google Sheets records, processing them in a high-efficiency JavaScript code node, and updating the sheet row-by-row.

![n8n CRM Data Clean Up Workflow](./Workflow%20Screenshot.png)

### Data Comparison: Before & After

#### ❌ Before Clean Up (Raw CRM Entries)
Notice the erratic names, broken email domains (e.g. `gmial.com`), inconsistent telephone number formats, unformatted budgets, and irregular dates.

![CRM Data Before Clean Up](./Before.png)

####  After Clean Up (Standardized CRM Entries)
Names are title-cased, email domains corrected, phone numbers normalized to `+880` international format, dates formatted to standard `YYYY-MM-DD`, budgets cleaned, and validation flags added.

![CRM Data After Clean Up](./After.png)

---

## 🛠️ Cleaning Rules & Engine (JavaScript)

The n8n Code node runs custom rules written in JavaScript:

* **Name Title-Casing:** Capitalizes names correctly, preserves honorifics (e.g., standardizing `md` or `MD` to `Md.`).
* **Email Corrector:** Wipes spaces, corrects common domain typos (e.g., `gmial.com` / `gmai.com` -> `gmail.com`, `yaho.com` -> `yahoo.com`), and validates format syntax.
* **Phone Standardization:** Strips non-digits, normalizes subscriber numbers starting with `0` or `880` to the international prefix `+880XXXXXXXXXX` (13 digits).
* **Date Normalizer:** Unifies various formats (`YYYY/MM/DD`, `DD-MM-YYYY`, `7 March 2026`, `March 3, 2026`) into standard ISO format (`YYYY-MM-DD`).
* **Budget Clean Up:** Normalizes currency symbols (`৳`, `$`), text labels (`Taka`, `Tk.`, `bdt`), and abbreviations (e.g., `50k` -> `50000`).
* **Category/Source Normalizer:** Groups lead sources (e.g. `fb`, `facebook ad` -> `Facebook Ad`) and lead statuses (`new` -> `New`, `qualified` -> `Qualified`).

---

## 🚀 Setup & Installation

Follow these steps to deploy this cleanup pipeline inside your own n8n instance:

### Prerequisites
* A running **n8n** instance.
* A **Google Sheets connection** set up in n8n (using Google Cloud OAuth2 credentials).
* A copy of a spreadsheet containing lead/customer data matching the headers: `Lead ID`, `Full Name`, `Email`, `Phone`, `City`, `Source`, `Status`, `Budget`, `Company`, `Notes`, `Last Contacted`, `Assigned To`.

### Step-by-Step Guide
1. **Clone this repository:**
   ```bash
   git clone https://github.com/safkat000/crm-data-cleanup.git
   cd crm-data-cleanup
   ```

2. **Import to n8n:**
   * In your n8n workspace, create a new blank workflow.
   * Click the **three dots** in the top-right corner and select **Import from File**.
   * Choose `CRM Data Clean Up.json` from this project directory.

3. **Configure Google Sheets Nodes:**
   * Double-click **Get row(s) in sheet** and **Update row in sheet** nodes.
   * Bind your **Google Sheets OAuth2 API** credentials.
   * Select your target spreadsheet from the spreadsheet dropdown (or map the spreadsheet ID).

4. **Execute:**
   * Click **Execute Workflow** to start the cleanup process on your target spreadsheet!
