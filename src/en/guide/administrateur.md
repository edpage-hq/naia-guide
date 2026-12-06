---
layout: doc
---

# Guide — Administrator

Manage accounts, billing and settings, and validate Cash operations.

As Administrator, you have access to almost the whole platform. Two areas stay closed to you: HR files and payroll, reserved for the HR manager and Management. Two-factor authentication is mandatory for you (see [Account security](./introduction#two-factor-authentication)).

## Accounts and access

In the menu's **Team** section:

- **Users**: create and manage accounts, assign one or more internal roles, or an external role. Role changes are recorded in the audit log. To remove access, suspend the account: a suspended account can no longer sign in, neither on the web nor on the mobile app.
- Also create from **Users** the accounts of the poles' **external contributors**, and those of external experts the HR pole must be able to assign to a project.
- **Account requests**: handle the creation or removal requests sent by the HR manager. Create the account (form or invitation), then mark the request handled; a removal suspends the account and takes away its roles.
- For an independent sales agent or a referrer, choose the **products entrusted** on their page (with the country and poles when creating). Under a reseller's exclusivity for that country, brand and poles, the creation is refused with a message. A product is withdrawn after 15 days' notice; entrusting it again during the notice cancels the withdrawal.

## Administration

The **Administration** section gathers:

- **Organizations**: clients and partners;
- **Project types**: each type's default phases, milestones and billing percentages, which pre-fill a new project;
- **Currencies**;
- **Settings**: the back-office values (payment delays, monitored deadlines, commission rates, lead assignment, support deadlines, forbidden words in codes…). A change takes effect immediately or at a future date, never in the past; the old value stays in the history, with its author and reason;
- **Letterhead**: the footer text of every issued document. Each change creates a new dated version; a document keeps the version in force when it was issued;
- **Legal templates**: the independent sales agent contract, referrer agreement, influence partner charter, product agreements. A published version is never edited: publish a new one, with a reason. The signatories concerned then sign it again;
- **Pole submissions**: see below;
- **Exchanges with the products**: the messages exchanged with ERA, ELEIS, Kura and SEDVER. A failed or pending message can be resent from here;
- **WHMCS products**: the mapping between WHMCS products and the grid's offers. An unknown product waits to be sorted here;
- **Series**: the read-only register of document series and number prefixes (CCI, CAA, FAC, ANT…). For each: what it stands for, an example, whether Naia manages it or it is only a reference card, its confidentiality level (public, client, internal or restricted) and the next number of the year, shown without being used up. The Direction can open it too. Documents from before 2026 carry an earlier reference `ANT-AAAA-NNN`.

**Business-rule settings (Settings).** These values used to be fixed; they are now set on the tab shown, and the screens and messages that mention them display the value in force. Defaults are the former values.

| Setting                                        | Tab         | Default          | Effect                                                                                                                                                                                    |
| ---------------------------------------------- | ----------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Quote validity                                 | Commercial  | 30 days          | How long a sent quote can be signed                                                                                                                                                       |
| Share of whoever led to the payment            | Commissions | 70%              | Commission split between two sales members; the other gets the rest. Applies to splits recorded afterwards: a split already decided keeps its shares                                      |
| Minimum and maximum rate of a project referrer | Commissions | 5% and 15%       | Bounds of the rate in the referrer contract; the minimum cannot exceed the maximum                                                                                                        |
| Contract notice                                | Commercial  | 15 days          | Delay between the request to end a commercial contract and its effect                                                                                                                     |
| Product withdrawal notice                      | Commercial  | 15 days          | Delay before a product entrusted to a sales member is withdrawn                                                                                                                           |
| Contract decision reminder                     | Commercial  | 15 days          | Delay before the reminder sent to the Direction                                                                                                                                           |
| Catch-up window                                | Commercial  | 7 days           | Period during which a customer code can be caught up                                                                                                                                      |
| Data entry commitment validity                 | Commercial  | 15 days          | Time to sign the establishment's commitment                                                                                                                                               |
| Maximum age of a video                         | Commercial  | 62 days          | Oldest date accepted for a partner video                                                                                                                                                  |
| Maximum age of a lead contact                  | Commercial  | 30 days          | Oldest date accepted for a contact entered afterwards                                                                                                                                     |
| Near tasks in "Today"                          | Projects    | 2 days           | Overdue tasks, or due within this delay, show up for the project manager                                                                                                                  |
| Remote access durations                        | Support     | 1,2,4,8,24 hours | Durations offered to the customer; 1 to 8 ascending values, from 1 to 168                                                                                                                 |
| Remembered device duration                     | Security    | 30 days          | Time without an e-mailed code on a remembered browser. The code (15 minutes, 5 attempts) stays fixed                                                                                      |
| Default installment plan                       | Payments    | 50@0, 50@30      | Installments pre-filled by a proposal's "Split the payment", written percent@days: 2 to 6, each later than the previous (0 to 365 days), adding up to 100%. The salesperson can edit them |
| Gap between two added installments             | Payments    | 30 days          | Days added to the last installment when the salesperson adds one by hand                                                                                                                  |
| Contractor trial length                        | Commercial  | 6 months         | Trial of a new independent contractor's contract and of its single renewal (1 to 24). Contracts already opened keep their dates                                                           |
| ERA field sheet: score to invite               | Commercial  | 7 out of 10      | From this score a school is proposed for an invitation; must stay above the waitlist threshold                                                                                            |
| ERA field sheet: score to waitlist             | Commercial  | 5 out of 10      | From this score a school is waitlisted; below it, not retained                                                                                                                            |
| Reseller volume window                         | Resellers   | 12 months        | Months of paid activations counted for the white label minimum and the exclusivity objectives, and step between two yearly checks. Dates already stored do not move                       |
| Installation maintenance cycle                 | Resellers   | 12 months        | Months from going into service to the first maintenance due, then between two dues. Dues already stored do not move; the price list keeps its "from the 2nd year" wording                 |
| SEDVER renewal: alert to the Direction         | SEDVER      | 3 months         | Months before the renewal when the Direction is alerted and the invoice prepared; must stay the longest step                                                                              |
| SEDVER renewal: reminder                       | SEDVER      | 1 month          | Months before the renewal of the reminder to the client                                                                                                                                   |
| SEDVER renewal: mail and WhatsApp              | SEDVER      | 14 days          | Days before the renewal of the reminder by mail and WhatsApp                                                                                                                              |
| SEDVER renewal: cut warning                    | SEDVER      | 3 days           | Days before the renewal of the cut warning; the cut happens on the renewal date. The order of the four steps is checked on saving. A renewal already created keeps its dates              |
| SEDVER invoice link validity                   | SEDVER      | 1 month          | Months after the renewal during which the invoice link sent to a contact without an account stays valid                                                                                   |
| Data return after a hosting suspension         | Cash        | 3 months         | Months quoted in the blocking notice sent to the customer                                                                                                                                 |
| Commissioned months of a SEDVER service        | Commissions | 12 months        | Months of a SEDVER service that earn a commission; no effect while the network does not sell SEDVER                                                                                       |

The signed contract texts (15 days' notice, the 70% / 30% split and the six-month trial of the contractor contract) keep their value: changing one of these settings means the Direction publishes a new template version.

The SEDVER renewal message texts (MS-01 templates) stay editable by the Direction: if the ladder changes, it adjusts the durations quoted in their text.

**Contractor objectives.** The objectives copied to each new independent contractor contract are set in **Administration > Contractor objectives** (administrator and Direction): one line per product, month and indicator, with an optional reason; each change keeps its history. A month with no line has no target, only the monthly review, and months beyond the trial length are not copied. Contracts already opened keep their objectives: edit them contract by contract.

## Billing

In the **Billing** section:

- **Quotes** and **Proforma invoices**: create them freely, even before any project;
- **Invoices**: invoices for billable milestones are issued automatically by the Cash module when the milestone is validated. An invoice gets its number when issued; while it's a draft, it can be deleted. An issued invoice is never deleted: it's corrected with a **credit note**;
- **Delivery notes**: generate the delivery note and the certificate of completion, then send them to the client for signature;
- **Project commissions**: the former referrer commissions on projects, still to be paid. Since V3, a referrer earns nothing on a project.

Also prepare the **amendment** document requested by a project manager, and follow its signature by the client.

## Cash

In the Cash module you have the same rights as the cashier (see the [Cashier guide](./caissier)), plus:

- you create, rename and deactivate cash desks;
- you **validate or refuse expenses** (except your own requests, unless you're the only administrator), **transfers between cash desks** and **daily closings**;
- you can suspend, resume or cancel a **payment order**, with a reason;
- you stop a proposal's recurrences, with a reason;
- you set the **price on quote** of an offer (GED, ERA modules) from **Prices on quote**.

Whoever validates an operation doesn't pay it: Naia prevents it.

## Sales

You see and work all **Leads**, assign them with a reason, manage **Codes** (activation, suspension, reactivation, each time with a reason), keep the **Price grid** (offers and public prices) and follow **Partner videos**, **Applications**, **Commercial contracts** and **Sales commissions**. **Discounts to decide** are readable, but the sales managers decide.

## Approved resellers

You keep **Network > Resellers** and **Administration > Reseller price lists** like the Direction (see [the Management guide](./direction.md#approved-resellers)), including the **licence catalogue** and the discounts (the reseller price is computed, never typed): creating a reseller (outside Togo), authorizing a brand, sending contract RV-02, approving. You also validate the reseller's **technical training** on its file. An order form carries **licence lines** (complete pole or unit licences) subject to the ordering rules; **Add licences** on an installation orders licences without a new key, and the **partner code** entered by the reseller gives the partner 15% when the order is paid (see [the Management guide](./direction.md#approved-resellers)). The **waiver** of the school licence type stays with the Direction. You also activate the **paid activation orders** (reseller's file, **Activate and create the key**), follow the **Commercial > Installations** register and receive the alerts for late activations and for a key on two servers. You also record the **exclusivities** (amendment RV-03) on the reseller's file and follow the maintenance schedule; **lifting** an exclusivity or **moving** a white label brand under its minimum **to standard** stays with the Direction. When creating a commercial or a referrer, choose their **target poles**: creation is refused if an exclusive reseller covers that country, brand and poles. The "Approved reseller" role cannot be given from **Users**: it only exists by creating a reseller.

**Register of installations and access settings.** **Network > Resellers > Installations** lists **every** ERA installation, whoever sold it (edPage, the network or a reseller), with the seller, hosting, domain, last verification and status (status filter). An activated direct ERA sale creates the customer's installation there. You can **Fill in the server** (hosting mode, domain, access settings): the settings are encrypted and you **cannot read them back**, since only the Direction and the Support & Operations team read them, with an audit log line for each reading. The side service is called **server preparation of the institution**.

**Signed licence keys.** On an installation's card (**Network > Resellers > Installations**), only the administrator sees the licence key. When the ERA team gives you its server's **domain** and **fingerprint**, use **Register the server**: Naia issues the signed key, you copy it (**Copy the key** button, viewable again later) and hand it to the ERA team. This applies to a direct sale as well as to a reseller that has no fingerprint yet. If the server or the address changes, **Change server** (reason required) issues a new key and revokes the old ones. ERA checks its key with Naia every day: with no check for 3 days, you and the reseller get the "Key not verified" alert; at 7 days the installation goes **Read only**, then back to **Active** at the next check. These alerts are only sent once **Daily verification required** is set to "Yes" (Administration > Settings > Licences, once ERA confirms the daily call is live).

**White label and N2 support.** You keep the white label follow-up on the reseller's file (brand elements received, version built and signed, acceptance test; see [the Direction guide](./direction.md#approved-resellers)) and you provide the **N2 support**: **Commercial > Resellers' support**. Open a ticket, **Take in charge**, answer, then choose the status after sending. An **internal note** stays between you. For a white label institution, the reseller forwards the answer as it is: name neither edPage, nor Naia, nor a brand (Naia refuses to send it), and never contact the institution.

## Pole submissions

The **Pole submissions** page gathers what external contributors send that needs your intervention:

- **Project requests** (Commercial pole): pick the client (existing, or to create if new), appoint the project manager, adjust the name if needed, then click **Create the project**. The project is created with its reference and the project manager is notified.
- **Development needs to sort** (Support and Commercial poles): a need sent without a known project waits here for you to pick the project. **Create the task** adds it to the project, with a badge showing its origin.
- **Dismiss** removes an invalid submission; the audit log keeps a trace.

## SEDVER hostings

**Platforms > SEDVER** (administrator and Direction) lists the hostings of SEDVER's clients, by renewal date: client, domain, renewal date, yearly amount, **source and date of reception** (WHMCS, reprise or entry by hand) and state (active, suspended, ended). Filter by state or source, or search a domain or a client.

- **A hosting's card**: domain, server, SSL certificate, backups, physical infrastructure, last invoice, and where the information comes from. The history below keeps the receptions and corrections, with the value before and after.
- **Correct** a received value: the correction is written to the log (who, when, before, after). The source and the date of reception stay those of the last message received.
- **Enter a hosting**: for a hosting SEDVER did not send (source "Entered by hand"). A client cannot have the same domain twice; a line can carry several domains, as the client is invoiced.
- The **client's record** (Administration > Organizations) lists its hostings and their renewal date. A client with hostings cannot be deleted.
- New hostings do not arrive on their own yet: WHMCS sends no domain or renewal date, a flow on SEDVER's side is needed (see the API). Until then, enter them by hand. The renewal cycle starts from the renewal date: see **SEDVER renewals** below.

## SEDVER renewals

**Platforms > SEDVER > Renewals** (read by the administrator and the Direction) shows, by renewal date, each renewal: the hosting, who is billed, the state (invoice to validate, invoice sent, paid, cut off), the invoice and its PDF, and the eight message steps, done (with their date) or to come. Every day at 8 am Naia creates the renewal three months before the renewal date, prepares the invoice and tells the Direction; **it goes to the client only once the Direction has validated it**.

- **Settings and texts**: **Platforms > SEDVER > Messages** (edited by the Direction alone, read by you) holds the message texts and the account in charge of the "Hébergement SEDVER" projects. Until that account is set, no invoice is prepared and the Direction is told.
- **Cut-off**: on the renewal date, an unpaid invoice moves the renewal and the hosting to "Cut off" and **you are notified** (and the SEDVER team's address, if set): the technical cut-off stays to do by hand in SEDVER. When it is paid, the hosting is active again and you are told to restore the service.
- A reseller's establishment is billed and reminded **through the reseller alone**; in white label, the messages are neutral.
- These invoices get **no** generic unpaid reminders: only the renewal's own reminders go out.

## Import clients

**Management > Import clients** brings in what predates Naia, in five steps: the **clients**, then the **projects**, the **invoices**, the **SEDVER renewals** and the **documents**, each from its own CSV file (semicolon, UTF-8, 2 MB at most). A step stays closed until the previous one has been imported (the renewals only need the clients).

- **Simulate** runs the same processing as **Import**, then undoes it: the report says, row by row, what would be created, updated, left unchanged, skipped (with the reason) or refused (with the reason). Tick "Errors only" to see just the rows to fix, and **Download the report (CSV)** to keep it.
- A file can be run again: nothing is created twice. A faulty row does not stop the others. A file missing a column is refused as a whole.
- **Clients**: names are kept as they are. The deleted client (Renafat) is never created. To leave another client out, write its name in "Clients to leave out" (one per line); run a simulation first to see every row.
- **Projects**: choose the **project manager** (an active account allowed to manage projects) who will be entered on all the reprised projects. They keep their number (`PRJ-2026-001`…), are **completed**, with no phase or milestone; the project list has an **Origin** filter (Naia, reprised). A reprised project shows a "Reprised project (before Naia)" banner and the list of its invoices from before Naia.
- **Invoices**: kept as they are (`FAC-2026-001`… and `ANT-YYYY-NNN`), never modified, with no reminder or commission. Only `FAC-2026-007` is known to be paid.
- **SEDVER renewals** (fourth step, after the clients): one hosting per row of `04_renouvellements_sedver.csv` (client, domain, amount, renewal one year after the invoice), with the source "Reprise (import)". The five alert dates of the file are only **checked**: a "Date gap" is reported, the row is imported anyway and nothing of the gap is stored. A hosting already there is never changed (a correction by hand is not overwritten); an unknown client is an error on its row.
- **Documents** (fifth step, after the projects): the documents of the archive, from `05_documents.csv`, an optional `06_documents_emis.csv` and the **archive folder on the server** (a path: the folder is placed on the server, outside the public folder, before the import; the form does not upload it). Each « Retenu » row is filed on its project as an **internal** document: nothing is shared with the client. « Écarté » rows are reported with their reason, a missing file is a row error. Issued documents get their number (`CDC-2026-003`…) and the level « Client », but are left for the Direction to **share**. Running it again creates nothing twice (same content, same project). The import is recorded under your name: it is the Direction's validation.
- A reprised client's record shows what is left "To complete", its relation and its domains.

The counters restart after the last number imported: the next project will be `PRJ-2026-018`, the next invoice `FAC-2026-008`.

The edPage-ICO documents issued in Naia (specifications, scoping note…) also appear among the **project documents**, with their number and model (an « edPage-ICO » mention), with no second file: the client already received them at the emission. A file filed under the number of such a document joins it instead of creating a second one.

## Deposit and classify a document

Menu **Documents**: **Deposit**, then **To classify**. The principle: _Naia proposes, a person validates, then Naia files._ Nothing is filed without validation, and the original file is never changed.

1. **Deposit.** Drop a file or a batch (up to 50, 25 MB each; PDF, Word, Excel, PowerPoint, OpenDocument, PNG, JPG). A file already received (same content) is refused as a duplicate, with a link to the existing one.
2. **Read the proposal.** In **To classify**, open the document: the preview (PDF, images), what Naia read in it (model reference, project number, issue number, version, date) and its proposal: series, issue number, client, project, folder, confidentiality. The proposed number is the next free one; it is only taken at the validation.
3. **Correct if needed.** Change the series, the project, the client, the folder or the confidentiality. Every correction is recorded in the log (who, when, before, after).
4. **Validate** (one click if the proposal fits) or **Reject** (with a reason). The document is filed under the client and the project; the original file stays as it was.
5. **Share with the client.** A **client** or **public** document only appears in the client's space once the Direction or the administrator shares it: the client gets an e-mail with a link to Naia, never the file as an attachment.

Special cases: with no reference, Naia proposes a series from the name and the text (low confidence); a **new version** (same reference, same project) replaces the previous one, which stays in the history; an **older** version raises an alert and is only validated after an explicit, traced confirmation; a document with no project is filed on the client alone.

Levels: **public** and **client** (visible to the client once shared), **internal** (edPage staff, according to their rights on the project), **restricted** (administrator, Direction and the depositor: identity papers, statutes, commissions, codes). An internal document is never shared with the client.

Warnings: when reading a file, Naia flags (never blocking) a document of the **COM** series that contains "edPage group", the RCCM or the NIF, and an **internal** or **restricted** document without the word "Confidentiel". The orange box shows at the top of the page, before the validation: fix the document, or validate if the warning does not apply. Nothing is checked in an image.

Documents from before 2026: Naia reads the document date (you can correct it in the **Document date** field). Before 2026, the document gets an **ANT-YYYY-NNN** number at the validation (one counter per year, e.g. ANT-2024-001) instead of an issue number; the number it carried is kept (in the reference if empty, otherwise in the log).

### Off-Naia documents

Menu **Documents > Off-Naia**: the reference sheets of the documents Naia does not store (guides, trainings, references, communication, competitions, sessions, events). A sheet gives the **code** (e.g. edPage-ADC-SE-12), **title**, **version**, **series** (COM, CO, SE, EV, CI, AA, PI, JUR, INT, REF), the document's **location** and its **confidentiality**; it holds no file. Search by code or title, create a sheet (the code must be unique and of the chosen series) or open one to edit it: at the bottom of the sheet, the **history** shows who changed what, and when.

You see and validate every document received, and you can share with the client like the Direction.

## Blocking for non-payment and security

- When the Billing pole reports an **overdue** payment, you're alerted, like Management. From the project's page, decide to **Block the project** or **Don't block**. Once the payment is back up to date, **unblock the project**.
- Blocking is a "soft" lock: tasks already started finish, but no one can start a new task or validate a milestone. Everything else stays possible, including paying. Only the project concerned is blocked.
- The **Audit log** (Management section of the menu) traces the actions done on the platform.

## First-level support

Users' requests reach support (<support@edpage.net> and the Naia form), handled by the [support team](./equipe-support). You step in when the fix is yours: access, account wrongly suspended, invoice correction, unblocking a project.
