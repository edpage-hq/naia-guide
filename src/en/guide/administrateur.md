---
layout: doc
---

# Guide — Administrator

Manage accounts, billing and settings, and validate Cash operations.

The codes and acronyms on this page (ERA, SEDVER, BCA, RV-02, N2…) are explained in the [glossary](./glossaire). Your first sign-in is described in the [introduction](./introduction).

As Administrator, you have access to almost the whole platform. Three things stay closed to you: HR files and payroll (HR manager and Management), the settings only Management sees (expense approval thresholds, partner-code discount rate, SEDVER payment details, SEDVER project manager) and the **decision** on a commission payment contest (only Management rules on it). Two-factor authentication is mandatory for you (see [Account security](./introduction#two-factor-authentication)).

## Every day

You hold many roles: Naia warns you through the **Home** page, through notifications, and through what it does by itself every night.

**On Home** ("My tasks" block). Each group shows the oldest items and their total:

- **Expenses to approve**, **Register transfers to approve** and **Register closings to approve**: other people's operations, which you validate (never your own, unless you are the only administrator);
- **Expenses to pay**, **Payment orders to settle** and **Bank transfers to confirm**: what Cash still has to do, like the cashier;
- **Account requests** (sent by the HR manager) and **Submissions to approve** (sent by the poles);
- **Quote prices to set** (GED, modules).

**What only arrives by notification.** Open your notifications every morning:

- an **overdue** payment on a project: you decide whether to block it (see [Blocking for non-payment](#blocking-for-non-payment-and-security));
- a SEDVER renewal moved to "Cut off" (cut-off to do by hand) or paid after the cut-off (service to restore);
- licence alerts: "Key not verified" (only when "Daily verification enforced" is set to "Yes") and a key used on two servers;
- a paid activation that is **late**.

**What Naia does by itself.** A database backup around 1:30 am; unpaid reminders, task deadline reminders and the preparation of SEDVER renewals around 8 am; the release of payment orders after their pause, every 5 minutes; the release of held commissions around 6 am; the monthly lead report on the 1st of the month.

**Every morning.** Open **Home** and handle the Cash validations, then the account requests and the submissions. Read your notifications. If a message to or from a product failed, resend it from **Settings and access > Platforms > Exchanges**.

**Every month.** Review the active accounts and their roles (suspend those no longer needed), the WHMCS products waiting to be sorted, failed messages, SEDVER hostings whose renewal date is near, and the recent history of **Settings**. Read the audit log (**Settings and access > Activity log**) if something surprised you.

## Accounts and access

Under **Settings and access > Users and roles**:

- **Users**: create and manage accounts, request one or more internal roles, or an external role, and choose the **Unit** (Engineering & Consulting, Administration & Business development, Support & Operations). Under each role, the form shows which column of the rights grid it will follow. The list shows the family, the roles, those **awaiting approval**, the Unit, the status and the last access, with filters by role, status and Unit. At the top, choose **All**, **Internal team**, **Sales network**, **Resellers**, **Clients** or **Contractors**; each button shows its number of accounts. The **Internal team** is arranged by Unit (**No Unit** last). On a row, **View** opens the details; the actions menu (⋯) holds **Edit**, the status changes and **Delete**. When the HR manager has sent requests to handle, the **Account requests** button, with their number, shows at the top of the page.
- **Role approval**: a role you add from the form **opens nothing until the Direction has approved it**. So does an external contractor or collaborator invited from an **Engineering and projects** account. What depends on the role (commercial code, entrusted brands, rate, trade, organization, poles, right to invite) only applies on approval. A role you **remove** goes at once. No approval is needed for a client invited by a referrer, a reseller's creation, an accepted member's onboarding, a change to referrer, or the Employee role given with a staff file.
- **Unit manager**: this role is requested like the others and needs a **Unit** (one chosen in the same save counts). Without a Unit, both the request and the approval are refused. While a person holds or awaits it, you cannot remove their Unit, neither here nor on their staff file: remove the role first. Once the role is active, you cannot change their Unit either (the field is greyed out): the Direction does it, or you remove the role, then ask for it again with the new Unit. While the role is pending, the Unit can still change. See [Unit manager and titles](./introduction#unit-manager).
- **Status**: **Suspend** blocks sign-in (web and mobile) and keeps the roles; **Close** blocks and withdraws the roles (a reactivated account needs new approvals); **Reactivate** reopens the account. Never on your own account. The last active Direction account and the last administrator cannot be revoked, suspended, closed or deleted.
- **Direction accounts**: for an account that holds or awaits the Direction role, only a member of the Direction can change the e-mail address or password, or copy the invitation link; you can resend the invitation to its address, and the person changes the rest from their profile. An account requested with this role is created **by invitation** only, and requesting the role on an existing account cannot come with a change of e-mail or password.
- **No Direction account**: a banner on **Users** says so, and nobody can then approve. On the server, run `php artisan roles:appoint-direction account@address` (an existing, active, internal account); the command asks for confirmation and only acts when there is no Direction.
- Also create from **Users** the accounts of external experts the HR manager must be able to assign to a project.
- **Invite**: a user only sees the **Invite** page (**Settings and access** menu) if you tick, on their account, "Can invite users (delegate account creation for their own team)". This is optional: without it, they ask for an account through an account request. An invitation can only give the roles planned for their role (for example an Engineering and projects account invites external contractors and collaborators).
- **Account requests**: handle the creation or removal requests sent by the HR manager. Create the account (form or invitation), then mark the request handled; a removal **closes** the account and takes away its roles.
- For an independent sales agent or a referrer, choose the **brands entrusted** on their page (with the country and poles when creating). Under a reseller's exclusivity for that country, brand and poles, the creation is refused with a message. A brand is withdrawn after 15 days' notice; entrusting it again during the notice cancels the withdrawal.

## Access rights {#access-rights}

**Settings and access > Users and roles > Rights** shows who may do what: one row per back-office screen, one column per profile. In each cell: **V** view all, **v** view one's own, **C** create, **c** create for oneself, **M** change, **m** change one's own, **A** approve, **X** export, **—** no right. A person with several roles gets the sum of their rights.

- **Preparing a change**: click a cell, tick the rights you want and send. The change has **no effect** until the Direction approves it. It shows in the **To approve** tab. A second change on the same cell replaces the first; ticking the current rights again withdraws the request.
- **What does not change**: the sensitive settings row (10.4) cannot be edited, and the Direction always keeps control of users and roles (10.1).
- **For now, the grid blocks nobody**: access stays as described in this guide. Naia only notes the cases where the grid would answer differently, so that they can be fixed before it is switched on.

## Brand list {#brand-list}

**Settings and access > Brands > Brand list** shows the brands of the group: order, name, code, type, management (Naia or Kura), number of offers, activation and approval.

- **Adding**: **New brand**, then code, name, type, management and order, and **Send to the Direction**. The code (lower-case letters, digits, hyphen) cannot be changed afterwards. The brand appears nowhere else until the Direction has approved it.
- **Changing**: **Edit** on the row. The values in force stay until approval. Sending the values in force again withdraws the request.
- **Deactivating**: **Edit**, then set **Activation** to **Inactive**. The brand is no longer offered for new records; the history stays readable and existing records can still be changed. A brand is never deleted.
- **What a new brand allows**: leads, offers, proposals, training courses and tickets. It gives no commission, no discount, no reseller and no presentation session. Only a **Network brand** can be entrusted to a sales agent.

## Settings and registers {#settings-and-registers}

These screens are spread over the menus:

- **Clients and contracts > Clients > Clients**: clients and external contractors;
- **Settings and access > General settings > Project types**: each type's default phases, milestones and billing percentages, which pre-fill a new project;
- **Settings and access > General settings > Currencies**;
- **Settings and access > General settings > Settings**: the back-office values, grouped by tab (see [Back-office settings](#back-office-settings));
- **Settings and access > General settings > Letterhead**: the footer text of every issued document. Each change creates a new dated version; a document keeps the version in force when it was issued;
- **Documents > Templates** (legal templates): the independent sales agent contract, referrer agreement, influence partner charter, product agreements. A published version is never edited: publish a new one, with a reason. The signatories concerned then sign it again;
- **Projects > Projects > Submissions** (pole submissions): see below;
- **Settings and access > Platforms > Exchanges**: the messages exchanged with ERA, ELEIS, Kura and SEDVER. A failed or pending message can be resent from here;
- **Settings and access > Platforms > WHMCS products**: the mapping between WHMCS products and the grid's offers. An unknown product waits to be sorted here;
- **Documents > Codification register > Series**: the read-only register of document series and number prefixes (FAC for an invoice, ANT for a document from before 2026, CCI, CAA…). For each: what it stands for, an example, whether Naia manages it or it is only a reference card, its confidentiality level (public, client, internal or restricted) and the next number of the year, shown without being used up. The Direction can open it too. Documents from before 2026 carry an earlier reference `ANT-AAAA-NNN`.

**Contractor objectives.** The objectives copied to each new independent contractor contract are set in **Settings and access > General settings > Contractor objectives** (administrator and Direction): one line per brand, month and indicator, with an optional reason; each change keeps its history. A month with no line has no target, only the monthly review, and months beyond the trial length are not copied. Contracts already opened keep their objectives: edit them contract by contract.

## Back-office settings

The **Settings** screen (**Settings and access > General settings > Settings**) is reserved for the administrator. Values are grouped by tab. A change takes effect immediately or at a future date, never in the past; you give a reason, and the old value stays in the history with its author. Screens and messages that mention a setting display the value in force.

**Who decides.** Many settings commit the network and money: **Management** decides, and **you enter them** when asked. Do not change these values on your own. Two switches must **stay off until the ERA team confirms** its side is ready (already decided by Management):

- **Payment in two installments** (Payments tab): leave it on "No". While it is "No", the option is offered nowhere;
- **Daily verification enforced** (Licences tab): leave it on "No". While it is "No", no key alert is sent and no installation is marked.

The commission switchover date, "Per-payment commissions: switchover date" (Commissions tab), is also set on Management's decision: it stays empty until Management picks the date.

**What you do not see.** The expense approval thresholds, the partner-code discount rate, the SEDVER payment details and the SEDVER project manager are not in Settings: Management sets them from **Expenses**, **Prices** and **SEDVER messages**. A few settings have their own screen, like the contractor objectives (see [Settings and registers](#settings-and-registers)).

The defaults below are the former values. The signed contract texts (15 days' notice, the 70% / 30% split and the six-month trial of the contractor contract) keep their value: changing one of these settings means the Direction publishes a new template version. The SEDVER renewal message texts stay editable by the Direction: if the ladder changes, it adjusts the durations quoted in their text.

The codes quoted in the labels (EDI-, CI-08, BCA…) are explained in the [glossary](./glossaire).

### Commercial

| Setting                                   | Default          | Effect                                                                                                                                                                                                          |
| ----------------------------------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Words banned from partner codes           | predefined list  | Comma-separated. A code name containing one is refused.                                                                                                                                                         |
| Attribution of leads without a code       | balanced         | "balanced": shared evenly between the brand's active contractors. "manual": the sales manager assigns.                                                                                                          |
| First-contact delay (ERA, ELEIS)          | 48 hours         | Past this delay with no contact recorded, the lead goes to another contractor.                                                                                                                                  |
| Release of an inactive lead               | 60 days          | With no contact recorded for this long, the lead goes back to the sales manager.                                                                                                                                |
| Maximum lead protection                   | 365 days         | From the declaration, a lead protects its establishment for its holder for this long at most; after that a new declaration is accepted.                                                                         |
| Retention of unconverted prospects        | 3 years          | A prospect with no sale nor sent proposal, without activity for this long, is deleted with its leads, contacts and fingerprints.                                                                                |
| Frauds before a partner code is suspended | 2 frauds         | Once the Direction has found this many frauds on customers of the same partner code, the code is suspended automatically.                                                                                       |
| Proposal validity                         | 30 days          | A sent proposal is valid for this many days; after that, a new one must be made.                                                                                                                                |
| Discount cap                              | 5 %              | Highest discount a contractor may ask on an ERA licence or an ELEIS offer. The contract caps it at 5 %.                                                                                                         |
| Working days                              | 1,2,3,4,5        | Days of the week counted in working-hour delays: 1 = Monday … 7 = Sunday, comma-separated.                                                                                                                      |
| Response to a NEXTBOXX candidate          | 24 working hours | Delay for the first contact with a candidate, in working hours.                                                                                                                                                 |
| Sending a proposal                        | 48 hours         | Delay between the customer's request and the proposal being sent.                                                                                                                                               |
| Follow-up of an active ERA demo           | 7 days           | A contact is expected at least this often during an active demo.                                                                                                                                                |
| Follow-up of an inactive ERA demo         | 15 days          | A contact is expected at least this often during a demo without activity.                                                                                                                                       |
| Length of a demo                          | 60 days          | Length of the ERA or ELEIS demo, from when the lead moves to "Demo done"; its end is shown on the lead.                                                                                                         |
| Alert before a demo ends                  | 7 days           | The contractor is told this many days before the demo ends.                                                                                                                                                     |
| Follow-up of an active ELEIS company      | 15 days          | A contact is expected at least this often with an active company.                                                                                                                                               |
| Activity window                           | 15 days          | An ERA demo or an ELEIS company is active if it sent an activity signal within this many days.                                                                                                                  |
| Response to a discount request            | 24 hours         | Delay for the sales manager's decision.                                                                                                                                                                         |
| Monthly videos of an influence partner    | 3 videos         | The minimum number of videos a partner publishes each month. Below it, the sales manager is alerted at the start of the next month. 0 turns the check off.                                                      |
| Proof delay for a video                   | 3 working days   | The partner records the video link within this delay after publishing it; past it, the proof is marked late.                                                                                                    |
| Monthly channels of an influence partner  | 2 channels       | The minimum number of different channels (YouTube, TikTok, Instagram…) the partner publishes on in the month. Below it, the same alert as for videos. 0 turns the check off.                                    |
| Pause of an influence partner             | 60 days          | After this many days without a video, the partner's code is paused: it can no longer be shared. It becomes active again as soon as a new video is recorded. 0 turns the pause off.                              |
| Influence partner — reseller order        | 15 %             | On the reseller price (no discount) of a paid activation order, when the partner code the institution gave is older than the order. The partner never sees the reseller.                                        |
| Quote validity                            | 30 days          | Days a sent quote stays valid (the quote's validity date, and the automatic expiry of unsigned quotes).                                                                                                         |
| Contract notice of a contractor           | 15 days          | Length of the written notice when an independent contractor's contract ends before its term (other than for a serious breach). The signed contract's text keeps stating its own length.                         |
| Brand withdrawal notice                   | 15 days          | Time between withdrawing a brand from an independent contractor and taking its leads back. The signed contract's text keeps stating its own length.                                                             |
| Reminder to decide on a contract          | 15 days          | Days before the term of a contractor's contract when the Direction is reminded to decide (renew or not), and when it shows in its decisions inbox.                                                              |
| Code catch-up window                      | 7 days           | Days after a customer signs up during which the Direction can still attach a code to it, on proof of a recorded contact.                                                                                        |
| Data entry engagement validity (CI-08)    | 15 days          | Days the data entry engagement stays open for signature before it expires.                                                                                                                                      |
| Backdating of a partner video             | 62 days          | Oldest publication date an influence partner can record for a video.                                                                                                                                            |
| Backdating of a lead contact              | 30 days          | Oldest date of a contact entered after the fact in a lead's journal.                                                                                                                                            |
| Contractor trial length                   | 6 months         | Length, in months, of the trial of a new independent contractor's contract, and of its single renewal. Contracts already opened keep their dates. The signed contract's text keeps its own length (six months). |
| ERA field sheet: score to invite          | 7 / 10           | Score (out of 10) from which a school is proposed for an invitation, when the four mandatory criteria are met. Must stay above the waitlist threshold.                                                          |
| ERA field sheet: score to waitlist        | 5 / 10           | Score (out of 10) from which a school is waitlisted; below it, it is not retained. Must stay below the invitation threshold.                                                                                    |

### Commissions

| Setting                                            | Default         | Effect                                                                                                                                                                                                                              |
| -------------------------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Default referrer rate                              | 10 %            | Suggested when a referrer account is created.                                                                                                                                                                                       |
| Withholding on commissions                         | 0 %             | Tax withheld from the commissions paid to independent contractors, business referrers and influence partners. To set once a tax adviser validates it.                                                                               |
| Independent contractor — licences                  | 25 %            | ERA and ELEIS licences, poles and modules, on the price invoiced after discount, excluding maintenance and operator fees.                                                                                                           |
| Independent contractor — ELEIS cloud subscription  | 15 %            | On each monthly payment received, for the duration below.                                                                                                                                                                           |
| Independent contractor — NEXTBOXX                  | 10 %            | On each instalment received (30 / 40 / 30).                                                                                                                                                                                         |
| Business referrer — licences                       | 10 %            | ERA and ELEIS licences; the customer's first purchase only, once paid. Nothing on the cloud subscription.                                                                                                                           |
| Business referrer — NEXTBOXX                       | 5 %             | On each instalment paid of the customer's first purchase.                                                                                                                                                                           |
| Influence partner — licences                       | 15 %            | ERA and ELEIS licences, on the price after the customer's discount; first purchase only. Nothing on the cloud subscription.                                                                                                         |
| Influence partner — NEXTBOXX                       | 5 %             | Customer's first purchase only.                                                                                                                                                                                                     |
| Duration of recurring commissions                  | 12 months       | Monthly payments commissioned, and the window for additional sales after the first sale.                                                                                                                                            |
| NEXTBOXX withdrawal period                         | 15 days         | Days after the learner's admission before the first installment's commission is due; a withdrawal received meanwhile takes it back.                                                                                                 |
| New-country bonus                                  | 50000 FCFA      | Paid once per country to the contractor bound by an outside-Togo contract, on their first collected sale in the country.                                                                                                            |
| Outside-Togo additions — duration                  | 24 months       | Poles, modules and complementary offers sold by the outside-Togo contractor earn for this many months after the customer was tied.                                                                                                  |
| Outside-Togo maintenance                           | 10 %            | Share of the maintenance collected, for the contractor bound by an outside-Togo contract.                                                                                                                                           |
| Outside-Togo maintenance — duration                | 24 months       | Months after the customer was tied during which the maintenance share is due.                                                                                                                                                       |
| Outside-Togo turnkey hosting                       | 10 %            | Share of the hosting price sold with the licence, for the outside-Togo contractor.                                                                                                                                                  |
| Sheet generation day                               | 1               | Day of the month when Naia draws up the previous month's commission sheets.                                                                                                                                                         |
| Time to answer a sheet                             | 5 working days  | Working days the beneficiary has to validate or contest their sheet; without an answer, it is deemed validated.                                                                                                                     |
| Commission payout delay                            | 5 working days  | Working days after a commission sheet is validated to pay it; past that, the cashier is alerted.                                                                                                                                    |
| Per-payment commissions: switchover date           | empty           | From this date (YYYY-MM-DD), each commission is paid line by line, 3 working days after the payment; before it, and while the setting is empty, the monthly sheets of the old regime apply. Sheets already issued run their course. |
| Payout delay of a commission at the payment        | 3 working days  | Working days between the payment and the release of the commission's payment order (new regime).                                                                                                                                    |
| Window to contest a commission payment             | 5 working days  | Working days after the receipt date during which the member can contest a commission payment.                                                                                                                                       |
| Window to decide a contest                         | 10 working days | Working days the Direction has to decide a member's contest; past that, a delay alert is sent.                                                                                                                                      |
| Share of who led to the payment (commission split) | 70 %            | Share of the member who led the establishment up to the licence payment; the other participant gets the rest. Applies to splits recorded afterwards: a split already decided keeps its shares.                                      |
| Minimum rate of a project referrer                 | 5 %             | Lower bound of the commission rate agreed in the business referral contract (contrat actuellement inutilisé). Cannot exceed the maximum rate.                                                                                       |
| Maximum rate of a project referrer                 | 15 %            | Upper bound of the commission rate agreed in the business referral contract (contrat actuellement inutilisé). Cannot be below the minimum rate.                                                                                     |
| Commissioned months of a SEDVER service            | 12 months       | Months of a SEDVER service that earn a commission (annex C.6). No effect while the network does not sell SEDVER.                                                                                                                    |

### Payments

| Setting                               | Default     | Effect                                                                                                                                                                                                                                                                                                |
| ------------------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Payment in two installments           | No          | Leave on "No" until the ERA team has confirmed that ERA reads the key's expiry date: while "No", the "Two installments" option is offered nowhere.                                                                                                                                                    |
| First installment                     | 60 %        | Share of the licence paid at the order for an institution paying in two installments.                                                                                                                                                                                                                 |
| Balance: minimum delay                | 3 months    | The balance is due at the earliest this many months after the proposal is sent.                                                                                                                                                                                                                       |
| Balance: maximum delay                | 6 months    | The balance is due at the latest this many months after the proposal is sent.                                                                                                                                                                                                                         |
| Balance: reminder before the due date | 7 days      | Days before the balance is due when the customer and the attached member get a reminder (once).                                                                                                                                                                                                       |
| Balance: grace days                   | 15 days     | Days after the unpaid balance's due date before the provisional key expires; it is also the length added to the due date in the provisional key.                                                                                                                                                      |
| Default installment plan              | 50@0, 50@30 | Installments pre-filled by the "Split the payment" button of a proposal, written percent@days: "50@0, 50@30" = 50 % when sent, then 50 % 30 days later. 2 to 6 installments, each later than the previous one (0 to 365 days after sending), adding up to 100 %. The salesperson can still edit them. |
| Gap between two added installments    | 30 days     | Days added to the last installment when the salesperson adds one by hand to a proposal.                                                                                                                                                                                                               |

### Licences

| Setting                     | Default | Effect                                                                                                                            |
| --------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------- |
| "Key not verified" alert    | 3 days  | Days without a verification of the key before the administrator and the reseller are alerted (once).                              |
| Switch to read only         | 7 days  | Days without a verification of the key before the installation goes "Read only"; the next verification restores it.               |
| Daily verification enforced | No      | Leave on "No" until the ERA team has put the daily call into service: while "No", no alert is sent and no installation is marked. |

### Resellers

| Setting                                         | Default        | Effect                                                                                                                                                                                                   |
| ----------------------------------------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Order activation delay                          | 5 days         | Working days after the full payment of an activation order; beyond it, the Direction and the administrator are alerted.                                                                                  |
| First maintenance reminder                      | 30 days        | Days before the yearly maintenance due date when the reseller gets its first reminder.                                                                                                                   |
| Second maintenance reminder                     | 7 days         | Days before the due date when the reseller gets its second reminder.                                                                                                                                     |
| Delay before maintenance is cut off             | 15 days        | Days after an unpaid due date when the institution's maintenance is cut off (updates, alerts, N2 support).                                                                                               |
| Minimum yearly volume, white label              | 5 activations  | Activations paid over the volume window (12 months by default), all poles; below it, the Direction is alerted on the anniversary of the approval.                                                        |
| Exclusivity objective, standard                 | 7 activations  | Activations paid over the volume window (12 months by default) to obtain and renew the exclusivity (objective route).                                                                                    |
| Exclusivity objective, white label              | 10 activations | Activations paid over the volume window (12 months by default) to obtain and renew the exclusivity (objective route).                                                                                    |
| Prepaid purchase for exclusivity, standard      | 3 activations  | Activations paid when the amendment is signed (prepaid route).                                                                                                                                           |
| Prepaid purchase for exclusivity, white label   | 5 activations  | Activations paid when the amendment is signed (prepaid route).                                                                                                                                           |
| Inactivity of a member in place (exclusivity)   | 12 months      | Months without a sale or a lead after which a member on an exclusivity's list is flagged to the Direction, which may remove them.                                                                        |
| List of establishments of a terminated reseller | 15 days        | Days a reseller whose contract ended has to hand over the list of its establishments and their contacts.                                                                                                 |
| Taking a P1 ticket in charge                    | 2 hours        | Working hours (within the working day, Lomé time) to take a blocking N2 ticket in charge; after that, the Direction and the administrator are alerted.                                                   |
| Taking a P2 ticket in charge                    | 4 hours        | Working hours (within the working day, Lomé time) to take a major N2 ticket in charge.                                                                                                                   |
| Taking a P3 ticket in charge                    | 9 hours        | Working hours (within the working day, Lomé time) to take a minor N2 ticket in charge. With the 8:30 to 17:30 day, 9 h = 1 working day and 18 h = 2 working days.                                        |
| Taking a P4 ticket in charge                    | 18 hours       | Working hours (within the working day, Lomé time) to take an N2 request in charge. With the 8:30 to 17:30 day, 9 h = 1 working day and 18 h = 2 working days.                                            |
| Solution of a P1 ticket                         | 9 hours        | Working hours (within the working day, Lomé time) to give the solution or a workaround to a blocking N2 ticket. With the 8:30 to 17:30 day, 9 h = 1 working day and 18 h = 2 working days.               |
| Solution of a P2 ticket                         | 18 hours       | Working hours (within the working day, Lomé time) to give the solution or a workaround to a major N2 ticket. With the 8:30 to 17:30 day, 9 h = 1 working day and 18 h = 2 working days.                  |
| Reseller volume window                          | 12 months      | Months counted for the paid activations (white label minimum, exclusivity objectives), and the step between two yearly checks: next volume check, exclusivity renewal. Dates already stored do not move. |
| Installation maintenance cycle                  | 12 months      | Months from an installation going into service to its first maintenance due, then between two dues. Dues already stored do not move; the price list keeps its "from the 2nd year" wording.               |

### SEDVER

| Setting                                | Default  | Effect                                                                                                                                                                                                                             |
| -------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SEDVER renewal: alert to the Direction | 3 months | Months before the renewal date when the Direction is alerted and the invoice prepared. Must stay the longest step. A renewal already created keeps its dates; the MS-01 message texts, which the Direction edits, are not changed. |
| SEDVER renewal: reminder               | 1 months | Months before the renewal date of the reminder to the client. Must stay between the alert and the mail with WhatsApp.                                                                                                              |
| SEDVER renewal: mail and WhatsApp      | 14 days  | Days before the renewal date of the reminder by mail and WhatsApp. Must stay between the reminder and the cut warning.                                                                                                             |
| SEDVER renewal: cut warning            | 3 days   | Days before the renewal date of the cut warning. The cut happens on the renewal date itself.                                                                                                                                       |
| SEDVER invoice link validity           | 1 months | Months after the renewal date during which the invoice link sent to a contact without an account (an establishment's reseller) stays valid.                                                                                        |

### Cash

| Setting                                | Default      | Effect                                                                                                                                                      |
| -------------------------------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pause before payment                   | 48 hours     | How long an automatic payment order stays paused: the administrator or the Direction can suspend or cancel it.                                              |
| Reminders before the due date          | 30,7 days    | Days before a recurrence's due date (subscription, maintenance, renewal) when the customer gets a reminder, comma-separated.                                |
| Follow-ups after the due date          | 3,10,20 days | Days after the due date when an unpaid amount is followed up, comma-separated.                                                                              |
| Grace period                           | 30 days      | After it, an unpaid amount is reported to the Direction, which decides on blocking (section 7).                                                             |
| Notice before blocking a product       | 7 days       | After the grace period, the ERA or ELEIS customer is told; their product is blocked at the end of this notice if still unpaid.                              |
| SEDVER team address                    | empty        | An unpaid SEDVER server (VPS, cloud, dedicated) collected by the Caisse is reported to it after the grace period: it decides on the suspension (section 7). |
| Data return after a hosting suspension | 3 months     | Months a customer's data is kept and returnable once its hosting is suspended for non-payment; quoted in the blocking notice sent to the customer.          |

### Billing

| Setting            | Default | Effect                                                                                                                                              |
| ------------------ | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Invoice due period | 15 days | Payment period suggested by default when an invoice is created.                                                                                     |
| VAT rate           | 0 %     | Prices of the grid and of invoices include VAT: documents show the VAT included. To set once a tax adviser validates it; 0 while it does not apply. |

### Support

| Setting                                         | Default                   | Effect                                                                                                                                                             |
| ----------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Response time                                   | 24 h (24 = 1 working day) | Time to answer a ticket, where 24 means one working day, counted inside the business day (Lomé time), except for the ELEIS licence.                                |
| Evaluation visit delay                          | 5 working days            | Working days, after the request, to carry out an evaluation visit (GED, ERA module).                                                                               |
| ELEIS licence times                             | 4,24,72 hours             | Times by severity: critical, major, minor, comma-separated. Major and minor: 24 means one working day. Critical: hours counted day and night, on working days.     |
| Start of the business day                       | 08:30                     | Lomé time (HH:MM) at which ticket delays start to run, on working days that are not public holidays.                                                               |
| End of the business day                         | 17:30                     | Lomé time (HH:MM) at which they stop; it must come after the start.                                                                                                |
| Alert before breach                             | 75 %                      | Share of the time used up when the agent is alerted; on breach, the ticket is escalated to the Direction.                                                          |
| Remote access durations offered to the customer | 1,2,4,8,24 hours          | Durations, in hours, offered to a customer allowing a remote intervention. 1 to 8 values separated by commas, from 1 to 168, in ascending order (e.g. 1,2,4,8,24). |

### Training

| Setting                               | Default    | Effect                                                                                                                                 |
| ------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Quiz threshold                        | 80 %       | Minimum quiz score to validate an independent contractor's, business referrer's or influence partner's training.                       |
| Independent contractor training delay | 10 days    | The independent contractor's training must be validated within this delay after their account is created; past it, an alert is raised. |
| Wait between two quiz attempts        | 30 minutes | Time to wait before retaking the online quiz after a fail. 0 allows an immediate retry. Attempts are unlimited.                        |

### Onboarding

| Setting                        | Default                     | Effect                                                                                                                                                     |
| ------------------------------ | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Invitation link validity       | 7 days                      | How long the personal link sent to the candidate lasts; an expired link is sent again in one click.                                                        |
| Counter-signature              | automatic                   | "automatic": the Direction's recorded signature as soon as the candidate signs; "manual": the Direction counter-signs itself. To be validated by a lawyer. |
| Representative of edPage group | La Direction d’edPage group | Name and capacity printed in the contracts, agreements and charters.                                                                                       |

### Security

| Setting                    | Default | Effect                                                                                                                                                |
| -------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Remembered device duration | 30 days | Days a browser remembered after an e-mailed sign-in code does not have to enter it again. The code itself (15 minutes, 5 attempts) is not adjustable. |

### Projects

| Setting              | Default | Effect                                                                                                                                  |
| -------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Tasks due in "Today" | 2 days  | The tasks of a project manager's projects due within this many days (or already late) show on their home page. 0: only those due today. |

### HR

| Setting              | Default | Effect                                                                                     |
| -------------------- | ------- | ------------------------------------------------------------------------------------------ |
| Staff deadline alert | 30 days | Days before the end of a trial or of a fixed-term contract when the HR manager is alerted. |
| Staff file retention | 5 years | How long a file is kept after the departure, to validate by a lawyer.                      |

### Payroll

| Setting                                | Default    | Effect                                                                                                     |
| -------------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------- |
| Employee CNSS (Togo)                   | 4 %        | Employee share of the social contributions, on the gross. To validate by a payroll expert.                 |
| Employer CNSS (Togo)                   | 17.5 %     | Employer share of the social contributions, on the gross, planned as an expense. To validate by an expert. |
| Professional expenses deduction (Togo) | 28 %       | Share of the taxable pay deducted before the income tax scale. To validate by an expert.                   |
| Yearly income tax scale (Togo)         | Togo scale | 'from: rate' brackets, in FCFA per year, comma-separated. To validate by an expert.                        |
| Overtime increase                      | 25 %       | Increase applied to the hourly rate (base salary ÷ monthly hours).                                         |
| Monthly hours                          | 173.33 h   | Basis of the hourly rate.                                                                                  |
| Social charges and taxes due day       | 15         | Day of the next month when the contributions and the withheld tax are due.                                 |

## Billing

Under **Finance > Billing**:

- **Quotes** and **Proforma invoices**: create them freely, even before any project;
- **Invoices**: invoices for billable milestones are issued automatically by the Cash module when the milestone is validated. An invoice gets its number when issued; while it's a draft, it can be deleted. An issued invoice is never deleted: it's corrected with a **credit note**;
- **Delivery notes**: generate the delivery note and the certificate of completion, then send them to the client for signature;
- **Project commissions** (**Finance > Commissions > Projects**): the former referrer commissions on projects, still to be paid. From now on, a referrer earns nothing on a project.

Also prepare the **amendment** document requested by a project manager, and follow its signature by the client.

## Cash

In the Cash module you have the same rights as the cashier (see the [Cashier guide](./caissier)), plus:

- you create, rename and deactivate cash desks;
- you **validate or refuse expenses** (except your own requests, unless you're the only administrator), **transfers between cash desks** and **daily closings**;
- you can suspend, resume or cancel a **payment order**, with a reason;
- you stop a proposal's recurrences, with a reason;
- you set the **price on quote** of an offer (GED, ERA modules) from **Settings and access > Brands > Prices on quote**.

Whoever validates an operation doesn't pay it: Naia prevents it.

## Sales

These screens are under **Sales & marketing > Leads, prospects and discounts** (**Leads**, **Discounts**, **Prices**), under **Sales & marketing > Network management** (**Codes**, **Applications**, **Contracts**, **Publications**) and under **Finance > Commissions > Sales**.

You see and work all **Leads**, assign them with a reason (**Assign** button at the top of the page; territory, split and tied code are in its **Assignment** tab), manage **Codes** (activation, suspension, reactivation, each time with a reason), keep the **Prices** (offers and public prices: one table per brand, with **New offer** and, on each offer, **New price**, **Edit** and **History**) and follow **Partner videos**, **Applications**, **Commercial contracts** and **Sales commissions**. **Discounts to decide** are readable, but the sales managers decide.

## Approved resellers

You keep **Sales & marketing > Reseller management** and **Settings and access > Brands > Reseller prices** like the Direction (see [the Management guide](./direction.md#approved-resellers)), including the **licence catalogue** and the discounts (the reseller price is computed, never typed): creating a reseller (outside Togo), authorizing a brand, sending the reseller's contract (RV-02), approving. You also validate the reseller's **technical training** on its file (**Brands and prices** tab). An activation order form (**BCA**) carries **licence lines** (complete pole or unit licences) subject to the ordering rules; **Add licences** on an installation orders licences without a new key, and the **partner code** entered by the reseller gives the partner 15% when the order is paid (see [the Management guide](./direction.md#approved-resellers)). The **waiver** of the school licence type stays with the Direction. You also activate the **paid activation orders** (reseller's file, **Orders** tab, **Activate and create the key**), follow the **Clients and contracts > Installations** register and receive the alerts for late activations and for a key on two servers. You also record the **exclusivities** (exclusivity amendment RV-03) in the **Exclusivities** tab of the reseller's file and follow the maintenance schedule (**Installations and maintenance** tab); **lifting** an exclusivity or **moving** a white label brand under its minimum **to standard** stays with the Direction. When creating a commercial or a referrer, choose their **target poles**: creation is refused if an exclusive reseller covers that country, brand and poles. The "Approved reseller" role cannot be given from **Users**: it only exists by creating a reseller.

**Register of installations and access settings.** **Clients and contracts > Installations** lists **every** ERA installation, whoever sold it (edPage, the network or a reseller), with the seller, hosting, domain, last verification and status (status filter). An activated direct ERA sale creates the customer's installation there. You can **Fill in the server** (hosting mode, domain, access settings): the settings are encrypted and you **cannot read them back**, since only the Direction and the Support & Operations team read them, with an audit log line for each reading. The side service is called **server preparation of the institution**.

**Signed licence keys.** In the register (**Clients and contracts > Installations**), **Hosting and key** column, only the administrator and Management see the licence key; **Register the server** and **Change server** are reserved for the administrator. When the ERA team gives you its server's **domain** and **fingerprint**, use **Register the server**: Naia issues the signed key, you copy it (**Copy the key** button, viewable again later) and hand it to the ERA team. This applies to a direct sale as well as to a reseller that has no fingerprint yet. If the server or the address changes, **Change server** (reason required) issues a new key and revokes the old ones. ERA checks its key with Naia every day: with no check for 3 days, you and the reseller get the "Key not verified" alert; at 7 days the installation goes **Read only**, then back to **Active** at the next check. These alerts are only sent once **Daily verification required** is set to "Yes" (Settings > Licences). Leave it on "No" until the ERA team confirms the daily call is live.

**White label and N2 support** (level-2 support takes over what the reseller cannot solve alone). You keep the white label follow-up on the reseller's file (brand elements received, version built and signed, acceptance test; see [the Direction guide](./direction.md#approved-resellers)) and you provide the **N2 support**: **Support and operations > Resellers**. The list of open tickets puts first those late to be taken in charge, then follows priority. Open a ticket, **Take in charge** (at the top of the page), answer, then choose the status after sending. An **internal note** stays between you. For a white label institution, the reseller forwards the answer as it is: name neither edPage, nor Naia, nor a brand (Naia refuses to send it), and never contact the institution.

## Pole submissions

The **Projects > Projects > Submissions** page gathers the requests that need your intervention. For each one, **Process** opens a window:

- **Project requests** (Commercial pole): pick the client (existing, or to create if new), appoint the project manager, adjust the name if needed, then click **Create the project**. The project is created with its reference and the project manager is notified.
- **Development needs to sort** (Support and Commercial poles): a need sent without a known project waits here for you to pick the project. **Create the task** adds it to the project, with a badge showing its origin.
- **Dismiss** removes an invalid submission; the audit log keeps a trace.

## SEDVER hostings

SEDVER is edPage's website hosting activity. **Settings and access > Platforms > SEDVER** (administrator and Direction) lists the hostings of SEDVER's clients, by renewal date: client, domain, renewal date, yearly amount, **source and date of reception** (WHMCS, reprise or entry by hand) and state (active, suspended, ended). Filter by state or source, or search a domain or a client.

- **A hosting's card**: domain, server, SSL certificate, backups, physical infrastructure, last invoice, and where the information comes from. The history below keeps the receptions and corrections, with the value before and after.
- **Correct** a received value: the correction is written to the log (who, when, before, after). The source and the date of reception stay those of the last message received.
- **Enter a hosting**: for a hosting SEDVER did not send (source "Entered by hand"). A client cannot have the same domain twice; a line can carry several domains, as the client is invoiced.
- The **client's record** (**Clients and contracts > Clients > Clients**) lists its hostings and their renewal date. A client with hostings cannot be deleted.
- New hostings do not arrive on their own yet: WHMCS sends no domain or renewal date, a flow on SEDVER's side is needed (see the API). Until then, enter them by hand. The renewal cycle starts from the renewal date: see **SEDVER renewals** below.

## SEDVER renewals

**Management** validates SEDVER renewal invoices; you read them (**Settings and access > Platforms > Renewals**) and handle what falls to you: when an unpaid invoice moves the renewal to "Cut off" on the renewal date, **you are notified** (and the SEDVER team's address, if set) and the technical cut-off stays to do by hand in SEDVER. When it is paid, the hosting is active again and you are told to restore the service.

The message texts and the account in charge of the "Hébergement SEDVER" projects are edited by Management alone (**Settings and access > Platforms > SEDVER messages**); you read them. The detail of the cycle (three-month alert, validation, reminders, resellers) is in [the Management guide](./direction#sedver-renewals).

**Settings and access > Platforms > Kura and Sève** is read-only for you, as for Management (see [Kura and Sève](./direction#kura-and-seve)); messages exchanged with Kura are resent from **Settings and access > Platforms > Exchanges**.

## Import clients

**Clients and contracts > Clients > Data takeover** brings in what predates Naia, in five steps: the **clients**, then the **projects**, the **invoices**, the **SEDVER renewals** and the **documents**, each from its own CSV file (semicolon, UTF-8, 2 MB at most). A step stays closed until the previous one has been imported (the renewals only need the clients).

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

**Documents > Archives**: **Deposit**, then **Received documents**. The principle: _Naia proposes, a person validates, then Naia files._ Nothing is filed without validation, and the original file is never changed.

1. **Deposit.** Drop a file or a batch (up to 50, 25 MB each; PDF, Word, Excel, PowerPoint, OpenDocument, PNG, JPG). A file already received (same content) is refused as a duplicate, with a link to the existing one.
2. **Read the proposal.** In **Received documents**, open the document. The preview (PDF, images) is shown, with the **Open** (new tab) and **Download the file** buttons. The **Filing** tab holds the proposal: series, issue number, client, project, folder, confidentiality. The **Read by Naia** tab shows what Naia read (model reference, project number, issue number, version, date) and the **The file** tab, who deposited it, when and how. The proposed number is the next free one; it is only taken at the validation.
3. **Correct if needed.** Change the series, the project, the client, the folder or the confidentiality. Every correction is recorded in the log (who, when, before, after).
4. **Validate** (one click if the proposal fits) or **Reject** (with a reason). The document is filed under the client and the project; the original file stays as it was.
5. **Share with the client.** A **client** or **public** document only appears in the client's space once the Direction or the administrator shares it: the client gets an e-mail with a link to Naia, never the file as an attachment.

Special cases: with no reference, Naia proposes a series from the name and the text (low confidence); a **new version** (same reference, same project) replaces the previous one, which stays in the history; an **older** version raises an alert and is only validated after an explicit, traced confirmation; a document with no project is filed on the client alone.

Levels: **public** and **client** (visible to the client once shared), **internal** (edPage staff, according to their rights on the project), **restricted** (administrator, Direction and the depositor: identity papers, statutes, commissions, codes). An internal document is never shared with the client.

Warnings: when reading a file, Naia flags (never blocking) a document of the **COM** series that contains "edPage group", the RCCM or the NIF, and an **internal** or **restricted** document without the word "Confidentiel". The orange box shows at the top of the page, before the validation: fix the document, or validate if the warning does not apply. Nothing is checked in an image.

Documents from before 2026: Naia reads the document date (you can correct it in the **Document date** field). Before 2026, the document gets an **ANT-YYYY-NNN** number at the validation (one counter per year, e.g. ANT-2024-001) instead of an issue number; the number it carried is kept (in the reference if empty, otherwise in the log).

### Off-Naia documents

**Documents > Codification register > Reference sheets** (off-Naia documents): the reference sheets of the documents Naia does not store (guides, trainings, references, communication, competitions, sessions, events). A sheet gives the **code** (e.g. edPage-ADC-SE-12), **title**, **version**, **series** (COM, CO, SE, EV, CI, AA, PI, JUR, INT, REF), the document's **location** and its **confidentiality**; it holds no file. Search by code or title, create a sheet (the code must be unique and of the chosen series) or open one to edit it: at the bottom of the sheet, the **history** shows who changed what, and when.

You see and validate every document received, and you can share with the client like the Direction.

## Blocking for non-payment and security

- When the cashier reports an **overdue** payment, you're alerted, like Management. From the project's page, decide to **Block the project** or **Don't block**. Once the payment is back up to date, **unblock the project**.
- Blocking is a "soft" lock: tasks already started finish, but no one can start a new task or validate a milestone. Everything else stays possible, including paying. Only the project concerned is blocked.
- The audit log (**Settings and access > Activity log**) traces the actions done on the platform.

## First-level support

Users' requests reach support (<support@edpage.net> and the Naia form), handled by the [support team](./equipe-support). You step in when the fix is yours: access, account wrongly suspended, invoice correction, unblocking a project. The detail of requests is in the [support team](./equipe-support) guide.
