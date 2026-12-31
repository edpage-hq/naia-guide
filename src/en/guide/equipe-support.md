---
layout: doc
---

# Guide — Support team

Handle clients' requests and set up the products sold.

This guide is for three roles, which don't have the same screens:

| Role                   | What you have                                              | Where to read                                                                       |
| ---------------------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **Support agent**      | Tickets, ERA installations, your tasks                     | [Handling a ticket](#handling-a-ticket) and [ERA installations](#era-installations) |
| **Deployment officer** | Set-up projects, your tasks, ERA installations, no tickets | [Deployment officer](#deployment-officer)                                           |
| **NEXTBOXX team**      | Only the NEXTBOXX ticket queue                             | [Handling a ticket](#handling-a-ticket)                                             |

The three roles can be combined on one account: you then have each one's screens. First sign-in (code sent by e-mail, general terms, document to sign): see the [introduction](./introduction#first-sign-in). The abbreviations (ERA, ELEIS, NEXTBOXX, N1, N2…) are explained in the [glossary](./glossaire).

## Every day

Open **Home**. Under **My tasks** you see:

- **Unassigned tickets**: open tickets nobody has taken, the most urgent first (support agent and NEXTBOXX team);
- **My open tickets**: tickets assigned to you that aren't waiting for the client;
- **My ongoing tasks**: your project tasks, the most urgent first.

The NEXTBOXX team only sees its own queue's tickets. The deployment officer, who has no tickets, only sees their tasks.

Each ticket has a deadline (see [Deadlines](#deadlines)). You're alerted before it passes. If it does pass, Management is alerted in turn: so take the unassigned tickets first thing in the morning, before the ones that have time.

## Where tickets come from

Everything becomes a ticket in **Support and operations**:

- Naia's form (**My requests to edPage** for sales actors);
- the <support@edpage.net> mailbox. A reply to a support e-mail adds to the original ticket;
- product clients' customer area.

Tickets are sorted into **queues**:

- **Clients**;
- **Commercial network**: independent sales agents, referrers and influence partners, with an answer within 24 business hours;
- **NEXTBOXX**: teaching questions and admission decisions, routed to the NEXTBOXX team.

Approved resellers don't write in these queues: their technical requests go through their own space (`TKN` tickets). The support agent and the administrator handle them.

**Reseller tickets (support agent).** **Support and operations > Resellers**: open a ticket, **Take in charge**, answer, then choose the status after sending. An **internal note** is not shown to the reseller. You are alerted of a new ticket and of a P1 not taken in charge by its delay. For a white label institution, name neither edPage, nor Naia, nor a brand (Naia refuses to send it), and never contact the institution. Deployment officers and the NEXTBOXX team do not have this list.

## Handling a ticket

In **Support and operations**, the list shows the **Open tickets**. Filters show the closed tickets or all tickets, and choose the queue, the priority (or **Priority to choose**), the level, the **Late** tickets only or those with a **Report owed**; the search covers the number, the subject and the requester. Late tickets come first, then the **P1** and **Critical** ones, then the others by deadline. The **New ticket** button records a request received by phone, WhatsApp, e-mail or in person: choose the **Channel**, the **Type** (request, anomaly, change, incident on data) and the **Priority**. An **incident on data** is always a P1.

On a ticket’s page, the **Follow-up** panel shows the priority, the type, the deadline, the agent, the level, the severity (when the ticket has one) and the category. It is on the right of the conversation on a computer, above it on a phone.

1. **Take it on**: click **Take in charge**; an open ticket becomes **Taken in charge** and, if it had no agent, is assigned to you. If the ticket shows **Priority to choose** (a request from the portal or by e-mail), choose it with **Edit the follow-up**: its deadline depends on it, counted from the creation. **Edit the follow-up** also changes the agent, the status, the priority, the type and the category (incident, request, question, product bug, visit, teaching, appeal against a refused discount). A chosen priority can be changed, not removed. The level (N1 or N2) is not changed here: see [Escalation to the N2](#escalation-n2).
2. **Check the support entitlement**, shown on the ticket. It follows the client's payment:
   - **Full support**: licence and maintenance up to date, or subscription up to date;
   - **In demo: full support**;
   - **Community only**: the free ELEIS CRM;
   - **Handled in WHMCS**: SEDVER clients are served in WHMCS, except direct clients;
   - **Unpaid: support suspended**: a payment due date of the client has passed. Support is suspended until it's paid; if in doubt, ask Management.
3. **Reply** to the client, or add an **internal note** they don't see.
4. **Resolve**: the requester is asked to confirm. They do so in their customer area (**Confirm the resolution** button, or a rating from 1 to 5); they get an e-mail if their address is not the customer area’s. Without an answer within **3 business days**, the ticket is closed automatically. A reply from them reopens it. With no known address, the ticket stays **Resolved**: close it yourself.

### Deadlines

Tickets of the **Clients** queue have a priority, which sets the commitment:

| Priority                           | Commitment                        | How it is counted           | Kept when the ticket is      |
| ---------------------------------- | --------------------------------- | --------------------------- | ---------------------------- |
| P1 · Blocked, leak or loss of data | intervention within 4 h           | day and night, weekends too | taken in charge, or answered |
| P2 · Trouble or anomaly            | correction within 5 business days | business days               | resolved                     |
| P3 · Question of use               | answer within 1 business day      | business days               | answered                     |
| P4 · Request for a change          | answer within 10 business days    | business days               | answered                     |

Business days exclude public holidays, and the day runs from 8:30 a.m. to 5:30 p.m. (Lomé time): a P3 opened on Tuesday at 5:15 p.m. is due on Wednesday at 5:15 p.m. A P1 opened at 10 p.m. is due at 2 a.m. These delays are settings: the administrator prepares them, Management validates them.

With the status **Waiting for the requester**, the delay of a P2, P3 or P4 is suspended, and resumes with their reply. A P1’s never stops. A ticket handled after its deadline shows **Handled late**, even once closed.

Other tickets keep their delay: 5 business days for an evaluation visit, one business day for a ticket without a priority and for the commercial network and NEXTBOXX queues. For an ELEIS licence, the severity gives the priority, and its own delay (4 h, 24 h or 72 h) applies when it is shorter. You’re alerted before the deadline passes, Management when it does.

### Client without maintenance or subscription

When Naia finds no maintenance, subscription or warranty in force, the ticket says so. The request is recorded all the same. Check, explain it to the requester, then click **Pass on to Sales**, once per ticket.

## Customer area

From the ticket, **Send the customer the link to their area** sends the client a **personal link** to their edPage customer area. Without an account, they create and follow their requests there, find their proposals and receipts, and give or withdraw their **consent to a remote intervention**: a consent covers one ticket, for a limited time, and it's traced.

## Evaluation visits

**Plan a visit**, on the ticket's page, sets the date; then write its report and costing, travel costs included.

## Escalation to the N2 {#escalation-n2}

**N1** is Support, **N2** Engineering and projects. On the ticket, under **Escalation**, click **Escalate to the N2** and fill in the **treatment report**: **Findings**, **Steps tried**, **Result**, **Hypothesis**, with up to 5 files if needed (PDF, JPG or PNG, 10 MB each). Without a report, the ticket does not go to the N2. For a **P1**, the findings and the steps are enough: **Complete the report** afterwards. Only an open ticket can be escalated.

Engineering can **Send back to the N1**, with a note; escalating again asks for a new report. The requester never sees the report, the notes or their files.

- **Escalate to development**: once the ticket is at the N2, a product bug becomes, with the **Escalate** button, a task on the chosen project, with the **Support** badge.

## Incident report of a P1 {#incident-report}

A **P1** does not close without an **incident report**. Click **File the incident report**: what happened, the cause, what was done and, if you wish, how to stop it happening again. It is due **5 business days** after the resolution; after that, a reminder is sent once. It can be corrected until the ticket closes.

If the requester confirms before it is filed, their confirmation is recorded and the ticket closes as soon as the report is filed.

## Incident on data {#data-incident}

As soon as a ticket gets the type **incident on data**, Naia alerts the Direction. The ticket shows two delays, counted in real hours, nights and weekends included: **Inform the Direction** (12 hours) and **Inform the clients concerned** (72 hours). Once it has really been done, record it with **Note that the Direction is informed** or **Note that the clients are informed**: this cannot be undone.

**Naia sends nothing to clients.** Open **Message prepared for the clients concerned**, fill in the blanks, have the Direction validate it, then send it yourself.

If the ticket says Naia alerted neither the Direction nor anyone, inform the Direction yourself.

## On-call duty {#on-call}

In the **Support and operations** menu, **On-call duty** has two tabs: **On-call schedule** and **Night alerts**. Support agents act; the Direction reads. The NEXTBOXX team and the deployment officer have no access.

### Schedule

A week runs from **Monday 8:30 to the next Monday 8:30**, Lomé time.

1. **Plan**: choose who is **On call** and the **Deputy**, two different people.
2. **Publish**, at least a week ahead: both are told. Later, publishing is still possible, with a warning.
3. Once published, **Replace**: choose the place, the new person and the **Reason**. The person replaced and the newcomer are told; the replacement stays shown on the week. Before publication, use **Change**.

A week with nobody is reported to the head of Support and the Direction as soon as it is less than 7 days away. So is a planned person who is on leave, has left or has no active account.

### Alerts of a P1

A **P1** ticket (opened, become P1 or reopened) alerts the person on call, **at any hour**, in the application and by e-mail. **WhatsApp is not connected**: keep your e-mail at hand at night.

Answer with one of these three: **Acknowledge** (**Night alerts** tab), **Take in charge** (ticket page) or a reply to the requester. An internal note does not count. **Acknowledge** takes the ticket in charge in your name.

Without acknowledgement after **30 minutes** (the delay can be changed in Settings), the deputy is alerted, then, after the same delay, the head of Support, or else the Direction. A person on leave or without an active account is passed over, and the screen says so. The resellers’ tickets (TKN) do not go through on-call duty.

## Backups {#backups}

**Support and operations > Backups** has two tabs: **Today’s backups** and **Restore tests**. Support agents record; the Direction reads.

Every morning, **Record today’s backups**: **Night backup** and **Backblaze backup copy**, each **Succeeded** or **Failed**, with **Observations**. There is one line per date; **Correct** changes it and **Record another morning** adds a forgotten one.

- A **failure** opens a **P2** ticket, once for that morning. It stays open even if you correct the line: close it from the tickets.
- On a working day with no entry at **10:00** (Lomé time, adjustable), Support is alerted.

Run at least one **restore test** a month: **Record a test** (date, establishment tested, duration in minutes, result, notes). The page gives the summary of the quarter. After a whole month without a test, the Direction is alerted.

These alerts start after your first entry.

## Schools satisfaction {#satisfaction}

**Support and operations > Satisfaction** lists the ERA and ELEIS schools of edPage, with their go-live, planned sending, score and status: **To send**, **No answer**, **Answered**, **Upcoming** or **No date**. The questionnaire is due **3 months** after the go-live, then every year after the last sending.

1. Send the questionnaire yourself (WhatsApp): **Naia sends nothing to the school**.
2. **Mark as sent**, with the sending date.
3. When the school answers, **Record the answer**: the score out of 10, the date and a comment.

Under **7**, the head of Support has to call the school: it shows under **Calls to make** and in their tasks. After the call, **Record the call**. The page gives the average of the quarter. This score is not the 1 to 5 rating of a ticket.

A school with **No date** has no go-live date in Naia: record it in **Due dates and reminders**. The client record has a **Satisfaction questionnaires** tab.

## Access {#access}

**Support and operations > Access** tells who has access to what. **Never write a password, a key or a token there**: Naia refuses a text that looks like one. Only say where the secret is kept.

- **Add an access**: the person, the system or tool, the level, the date and an optional note.
- **Remove**: first remove the access in the system, then record the date in Naia.
- **Mark as reviewed**: the quarterly review is done by Engineering.

When a departed person keeps an access, Support and the Direction are alerted the same day.

When an arrival is opened, you receive the notice **Arrival to prepare** with the person's name: prepare their accesses and equipment, then record the accesses here.

## Appeal against a refused discount

Management decides. If granted, the discount applies to the proposal still in draft.

## ERA installations

The **Clients and contracts** entry opens the register of every institution equipped with ERA, whoever sold it (edPage, the commercial network or an approved reseller). It's open to the support agent and the deployment officer. For both, it is the **Clients and contracts** menu. The NEXTBOXX team has no access.

### Reading the register

Each row gives the institution, its seller, the brand and formula (the reseller's name shows as plain text, with no link to their sheet), hosting and domain, the date the key was last verified, the **status** (**Active**, **Read only** or **Revoked**), the version, the in-service date and the maintenance. The filters at the top of the page search by brand, status, seller, maintenance or server.

What to look for:

- **Server not declared**: the installation has no registered server yet;
- **Key on two servers**: the same key is seen on two servers. That's abnormal: the administrator and Management are warned as you are; see it with the administrator;
- **Read only** or **Revoked**: the licence no longer works normally; also check the maintenance state;
- maintenance **Included** (first year), **Billed** (due date shown) or **Suspended** (unpaid).

Once a permanent key has been handed over to an institution, its line shows **Permanent key handed over on…** instead of the last verification: expect no more checks from it.

### Domain names

The **Domain names** tab (next to the register) says in whose name the domain of each ERA institution is registered: the institution, the reseller or SEDVER. **Record the holder** saves it for an installation that has a domain. **To transfer** lists the domains managed by SEDVER, with the institution's contact; it warns about institutions whose holder is not recorded yet. If the domain of an installation changes, the holder must be recorded again.

### Reading a server's access settings

When an institution hosts ERA on its own server, the reseller, the administrator or the contractor concerned has filed the settings needed to connect. They're encrypted and nobody sees them by default.

1. In the **Hosting** column of the row, click **Read the access settings**.
2. Note what you need: host, protocol, username, secret, notes.
3. Click **Hide** when you're done.

Each reading is written to the journal, under your name. Only read these settings for a specific intervention, and don't copy them into a ticket, an e-mail or a note.

### What you can't do

- See the **signed licence key**, copy a key, **Register the server** or **Change server**: this is reserved to the administrator (Management can see keys).
- File or replace the access settings: the reseller or the administrator provides them. If they're missing, the message **No access settings provided** shows: ask for them.
- Change a reseller, their orders or their maintenance.

Whom to ask: the **administrator** for a key, a server to register or change, a key on two servers; **Management** for a reseller or unpaid maintenance.

## Deployment officer

You have no access to tickets. Your work goes through projects and the installations register:

- **Projects**: the first paid sale of ERA or ELEIS opens a **set-up** or onboarding **project**. It's given to you; you run it like an ordinary project (see the [Project manager guide](./chef-projet-collaborateurs)). Nothing is invoiced on it: it's included in the sale. The client's user training sessions are attached to it, and the client enrols their participants from their customer area;
- **Projects > Milestones and tasks**: the tasks of these projects assigned to you;
- **Clients and contracts** (register of installations): the register and the reading of access settings, as for the support agent (see [ERA installations](#era-installations)). Read them to put a server in service or fix it, never out of curiosity.

## NEXTBOXX team

You see the tickets of the **NEXTBOXX** queue: teaching questions and admission decisions. A ticket is handled the same way as for the support agent (see [Handling a ticket](#handling-a-ticket)). You see neither the other queues nor the installations.

## Client records

**Clients and contracts > Clients**: you read a client's record (contacts, attachment, projects, due dates without the amounts, installations, tickets and satisfaction). You do not change it.

## Handovers of delivered projects {#handover}

**Projects > Projects > Handovers to Support** lists the delivered projects. Those waiting for your answer come first and are on your **Home** page. The manager of the Support and operations Unit answers; if there is none, a support agent or a deployment officer.

Open the handover, check the steps, the known points and the contact, then **Accept**, or **Return** with a reason. The page also lists the tickets of the project. Once it is accepted, you are told about the development requests sent for this project.

The project's external contractors see neither the handover nor the warranty; the access their mission gave them ends when it is delivered.

## Orders

**Projects > Orders**: you see the clients' orders, their amount, status and project. You can neither create nor validate one.

## Client contracts {#contracts}

**Clients and contracts > Contracts and appendices**: you see a client's contracts, their status and their dates, without the amounts or the text.

## Client due dates {#echeances}

**Clients and contracts > Due dates and reminders**, filter **To do by Support**: **Set to read only** (ELEIS subscription unpaid for 15 days), **Restore the access** (after payment) and **Close the free access** (free access not renewed). Do it on the product, then click **Record as done**: Naia cuts or restores nothing itself.

You can also **Record the go-live** of a contract and **Record a free access**. Amounts are not shown to you.

A subscription invoiced late is set to read only 15 days after the payment date of its invoice, not before.
