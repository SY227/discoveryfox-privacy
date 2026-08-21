# Discovery Fox Privacy Policy

**Last updated:** August 20, 2026

Discovery Fox (“Discovery Fox”, “we”, “us”) provides a directional public-website discovery audit that helps users understand what search engines and AI readers can find, understand, trust, cite, and act on.

This policy explains what data Discovery Fox processes, how it is used, where it is stored, and the choices you have.

---

## Summary

- **You enter a website domain.** Discovery Fox requests public content from that website to perform the audit.
- **Public-site scanning:** Discovery Fox may check the homepage, robots.txt, sitemap.xml, and up to three additional relevant public pages.
- **AI processing:** Selected public website content and derived site signals are sent to Google Gemini through Firebase AI Logic to generate the audit.
- **Local history:** Audit history, scan results, and completed-fix status are stored locally on your device.
- **Security:** Firebase App Check uses Apple App Attest or DeviceCheck to help protect requests to Firebase services.
- **No account. No ads. No cross-app tracking.**

---

## Data Discovery Fox processes

### 1) Website domain you enter

Discovery Fox processes the website domain you submit, such as `figma.com` or `notion.so`.

The app normalizes the domain into an HTTPS website address before beginning the audit.

**Purpose:** To identify the public website that you want Discovery Fox to analyze.

---

### 2) Public website requests

When you run a scan, Discovery Fox may request:

- the website homepage;
- `robots.txt`;
- `sitemap.xml`; and
- up to three additional public internal pages that appear useful for understanding the business, such as product, solution, pricing, customer, case-study, company, contact, demo, feature, or documentation pages.

Discovery Fox uses an ephemeral network session for these requests.

**Purpose:** To gather enough public information to create the requested discovery-readiness audit.

The website operator may receive standard network information associated with these requests, such as IP address, request headers, user agent, and requested URLs, according to that website’s own server logs and privacy practices.

---

### 3) Public website content and signals

Discovery Fox may process publicly available website information including:

- page URLs;
- page titles;
- meta descriptions;
- headings;
- visible page text;
- internal links;
- canonical URLs;
- robots and noindex signals;
- sitemap availability;
- structured-data types;
- call-to-action text; and
- observable proof, credibility, crawlability, clarity, citation-readiness, and actionability signals.

Discovery Fox also creates deterministic baseline scores and evidence from these public signals.

**Purpose:** To evaluate the website across Discovery Fox’s five discovery zones:

- Findable
- Clear
- Credible
- Citable
- Actionable

---

### 4) Information sent to Google Gemini

Discovery Fox uses Google Gemini through Firebase AI Logic to help generate the final audit.

The information sent to Gemini may include:

- the submitted domain;
- URLs of sampled public pages;
- page titles;
- meta descriptions;
- headings;
- structured-data types;
- call-to-action text;
- excerpts of publicly visible page content;
- locally calculated baseline scores;
- locally detected site signals and evidence; and
- instructions describing the requested audit.

Discovery Fox currently sends content from up to four sampled public pages to the model.

**Purpose:** To generate the audit headline, outside-in interpretation, zone assessments, prioritized fixes, and uncertainty statement.

Discovery Fox does not send private website analytics, Search Console information, conversion data, account credentials, or private company databases because the app does not have access to them.

---

### 5) AI-generated audit results

Gemini may generate or help generate:

- a discovery-readiness headline;
- a first-impression assessment;
- scores and summaries for the five discovery zones;
- three prioritized recommended fixes;
- explanations of why each fix matters;
- suggested next actions;
- evidence supporting recommendations; and
- an uncertainty statement.

Scores are directional public-site readiness signals. They are not search rankings, traffic forecasts, guarantees of AI citation, or guarantees of commercial outcomes.

---

### 6) Local audit history

Discovery Fox stores audit history locally on your device using on-device storage.

A saved site record may include:

- domain;
- audit results;
- discovery score;
- zone scores;
- evidence;
- recommended fixes;
- scan coverage;
- sampled page URLs;
- uncertainty;
- timestamps;
- completed-fix identifiers; and
- previous scan results used for comparisons.

Discovery Fox currently keeps up to:

- **10 website records**; and
- **12 recent scan results per website**.

**Purpose:** To let you reopen previous audits, mark fixes complete, rescan a website, and compare progress over time.

Saved audits remain on your device and are not uploaded to a Discovery Fox user account or cloud history service.

---

### 7) Completed-fix status

When you mark a recommended fix as complete or reopen it, Discovery Fox stores that status locally with the corresponding website record.

**Purpose:** To help you track work between scans and compare progress after rescanning.

---

### 8) Clipboard and sharing

If you tap **Copy**, Discovery Fox places the audit summary on the iOS clipboard.

If you tap **Share**, Discovery Fox opens the iOS share sheet with the audit summary.

**Purpose:** To let you copy, save, or share your audit through a destination you choose.

Any third-party app or service you select from the share sheet has its own privacy practices.

---

### 9) App security and device attestation

Discovery Fox uses **Firebase App Check** to help protect Firebase-connected services from unauthorized or fraudulent requests.

On supported Apple devices, App Check uses **Apple App Attest**. On older supported devices, it may use **Apple DeviceCheck**.

These services may process technical information such as:

- app attestation material;
- App Check tokens;
- app or device integrity signals; and
- technical information necessary to verify that requests originate from the authentic Discovery Fox app.

**Purpose:** Security, abuse prevention, and protection of Firebase and AI service access.

Firebase states that App Check attestation material is not retained by App Check itself. Attestation material sent to Apple is subject to Apple’s applicable policies. App Check tokens are governed by Firebase’s token and retention policies.

---

## What Discovery Fox does not collect

Discovery Fox does not:

- require a user account or login;
- collect your name, email address, phone number, contacts, photos, camera data, microphone data, or speech recordings;
- request precise location;
- connect to Google Analytics, Search Console, private website analytics, CRM systems, banking services, email, calendars, or social-media accounts;
- automatically access private website content;
- run advertising;
- sell personal data; or
- track users across other apps or websites for advertising.

---

## Third-party processing and equal protection

Discovery Fox uses third parties only to provide or secure app functionality:

- **Google Gemini through Firebase AI Logic:** Processes the public website context and audit prompt needed to generate the requested audit.
- **Google Firebase App Check:** Helps authenticate legitimate app requests and protect Firebase-connected services.
- **Apple App Attest / DeviceCheck:** Provides device or app attestation used by Firebase App Check.
- **Apple iOS services:** Provides local storage, clipboard, and share-sheet functionality.
- **Websites you audit:** Receive normal network requests when Discovery Fox retrieves their publicly available content.

Any third party that processes user data for Discovery Fox **provides the same or equal protection of user data** as stated in this policy and as required by Apple’s App Review Guidelines.

---

## Data retention and deletion

### Local audit history

Audit history remains locally on your device until it is removed.

You can delete a website record directly from **Your Sites** inside Discovery Fox.

Discovery Fox also automatically limits local history to up to 10 website records and up to 12 recent scans per website.

Deleting the app removes locally stored Discovery Fox data from the device, subject to normal iOS backup and restore behavior.

---

### Google Gemini

When Discovery Fox runs an AI-assisted audit, public website context and the associated prompt are transmitted to Google Gemini through Firebase AI Logic.

Google currently states that Gemini API:

- prompts;
- contextual information; and
- generated output

are retained for **55 days** for abuse monitoring and enforcement of Google’s prohibited-use policies.

Discovery Fox cannot directly delete information retained by Google for this abuse-monitoring period. Google's retention and deletion practices are governed by its applicable Gemini API policies and terms.

---

### Firebase App Check

Firebase App Check processes security attestation information and App Check tokens necessary to verify legitimate app requests.

Firebase states that App Check does not retain attestation material itself. When attestation material is sent to an attestation provider such as Apple, that provider’s terms and policies apply.

App Check token retention is governed by Firebase’s applicable App Check policies.

---

### Websites you audit

Websites requested by Discovery Fox may retain server or access logs according to their own privacy and retention policies.

Discovery Fox does not control those third-party website logs and cannot directly delete them.

---

## Your choices and consent

### Stop website processing

You control which website is scanned.

If you do not tap **Scan Website**, Discovery Fox does not perform the website audit or send the sampled website context to Gemini.

---

### Stop AI processing

You can stop future AI processing by not initiating a new scan or rescan.

A rescan performs a new public-site retrieval and AI-assisted audit.

---

### Delete local data

You can delete individual website records from **Your Sites** inside the app.

You can also delete the app to remove locally stored Discovery Fox data.

---

### Clipboard and sharing

Discovery Fox copies or shares an audit only when you deliberately choose the corresponding action.

You control which destination receives content from the iOS share sheet.

---

### Third-party deletion requests

For information retained by Google, Firebase, Apple, or websites you audit as part of their own processing, retention and deletion requests are governed by those providers’ respective policies.

---

## Public information and sensitive information

Discovery Fox is designed to analyze publicly accessible business websites.

Do not use Discovery Fox to intentionally process private, restricted, confidential, authenticated, or illegally obtained website content.

Public webpages may still contain personal or sensitive information. Discovery Fox processes only the public website material needed for the requested audit and does not intentionally create personal profiles from that information.

---

## Security

Discovery Fox is designed to minimize data collection and does not operate a user-account database.

Website requests use an ephemeral URL session, and audit history is stored locally on the device.

Firebase App Check is used to help protect Firebase and Gemini access from unauthorized clients.

No method of network transmission or electronic storage can be guaranteed to be completely secure.

---

## Children’s privacy

Discovery Fox is not directed to children under 13, and we do not knowingly collect personal information from children under 13.

---

## Changes to this policy

We may update this policy from time to time. The **Last updated** date above reflects the latest version.

---

## Contact

If you have questions or privacy requests regarding Discovery Fox, contact:

**Email:** Simon.Yam227@gmail.com
