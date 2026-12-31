---
layout: doc
---

# Introduction

Naia is **edPage group**'s management tool. It brings together, in one place:

- **projects**: phases, milestones, tasks, documents, signatures and messaging;
- **sales**: the sales network's codes, leads, proposals, discounts and commissions;
- the **Cash** module: receipts, expenses, payment orders and statements;
- **support**, **human resources**, **payroll** and **training**;
- **Management** steering: decisions to take and indicators.

This guide is organized by role. Each account only sees what concerns it: each page describes what you'll see in your own space.

## Roles on Naia

### Clients and external network

| Role                        | What they do on Naia                                                                   | Guide                                                     |
| --------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| **Client**                  | Follows their project, approves deliverables, signs and pays their invoices            | [Client guide](./client)                                  |
| **External contractor**     | Carries out the tasks a project manager gives them, uploads their invoices             | [External contractor guide](./partenaire)                 |
| **Referrer**                | Recommends clients with their `EDA-` code, follows their commissions                   | [Referrer guide](./apporteur-affaires)                    |
| **Independent sales agent** | Sells the brands entrusted to them with their `ED-` code, follows leads                | [Independent sales agent guide](./commercial-independant) |
| **Influence partner**       | Publishes videos with their `EDI-` code, follows the clients it brings                 | [Influence partner guide](./partenaire-influence)         |
| **Approved reseller**       | Resells ERA licences to its institutions, places its orders, follows its installations | [Approved reseller guide](./revendeur-agree)              |

### edPage group team

| Role                                                 | What they do on Naia                                                                    | Guide                                                                          |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **Engineering and projects**                         | Runs one or more projects end to end                                                    | [Engineering and projects & Collaborators guide](./chef-projet-collaborateurs) |
| **Collaborator**                                     | Carries out technical assignments (development, consulting, cybersecurity…)             | [Engineering and projects & Collaborators guide](./chef-projet-collaborateurs) |
| **Sales manager**                                    | Runs the sales network: leads, discounts, applications, contracts, commissions          | [Sales manager guide](./responsable-commercial)                                |
| **Cashier**                                          | Keeps the Cash module: receipts, payments, closings                                     | [Cashier guide](./caissier)                                                    |
| **Support agent, deployment officer, NEXTBOXX team** | Handles client tickets, sets up the products sold, answers NEXTBOXX teaching questions  | [Support team guide](./equipe-support)                                         |
| **HR manager, employee**                             | Keeps staff files, leaves and payroll; each employee sees their own file                | [Human resources guide](./ressources-humaines)                                 |
| **Training manager, trainer**                        | Keeps the training catalogue, sessions and validations                                  | [Training guide](./formation)                                                  |
| **Administrator**                                    | Manages accounts, prepares rights and settings, keeps brands, public prices and servers | [Administrator guide](./administrateur)                                        |
| **Management**                                       | Decides what is theirs to decide ("To decide") and follows indicators for all work      | [Management guide](./direction)                                                |

### Several roles on one account

A member of the edPage group team can hold several internal roles, for instance Engineering and projects and collaborator, or administrator and cashier. Their rights are then the sum of each role's rights, and their menus gather everything that matches those roles.

### Unit manager and titles {#unit-manager}

**Unit manager** is a role: it marks who heads one of the three Units. It combines with the other internal roles, needs a Unit on the account and requires two-factor authentication. The administrator asks for it, the Direction approves it. Once the role is active, only a permanent member of the Direction changes the person's Unit (never their own); otherwise, the role is removed and asked for again with the new Unit. It opens the expenses of the person's Unit (see [If you are a Unit manager](#unit-manager-expenses)) and its budgets (see [Your Unit's budgets](#unit-budgets)).

Depending on the trade role and the Unit, Naia shows a **title** in the list of users and on the staff file. A title is not a role and gives no rights:

| The person's roles                        | Unit                                       | Title shown                    |
| ----------------------------------------- | ------------------------------------------ | ------------------------------ |
| Unit manager and Engineering and projects | Engineering & Consulting (U1)              | Head of Engineering & projects |
| Unit manager and Sales manager            | Administration & Business development (U2) | Head of Sales & marketing      |
| Unit manager and Support agent            | Support & Operations (U3)                  | Head of Support & operations   |
| Unit manager, any other combination       | U1, U2 or U3                               | Unit manager (with the code)   |

A Unit manager also opens **Home > Direction dashboard > Eleven indicators**: they see the indicators given to their Unit and get an alert when one goes under its threshold (see [Eleven indicators](./direction#eleven-indicators)). They mark the alert as dealt with, with the action taken. The treasury and the receipts are shown to them only if they are also a cashier.

The Unit manager also reads the directory of all clients (**Clients and contracts > Clients**): the list and each record, without changing or exporting anything. A client's contracts, due dates, projects, invoices and tickets only show if another of their roles opens them. Searching by a hosting domain returns nothing for them.

**Project manager** is not a role: it is what a person is on a given project. The role that lets someone hold it is called **Engineering and projects**.

External roles (client, external contractor, referrer, independent sales agent, influence partner, approved reseller) stay alone on their account.

Some roles can't be held by the same person for the same operation: for instance, whoever validates an expense doesn't pay it. Naia tells you when an action is refused for that reason.

## Signing in

There is no open sign-up on Naia. Your account is opened in one of three ways:

- **by invitation**: you receive an e-mail with a link to activate your account and choose your password;
- **by the administrator**, who creates your account and gives you your credentials;
- **by application**, to join the sales network (independent sales agent, referrer or influence partner): open the "Join the edPage network" page (Naia's address followed by `/rejoindre`) or the form of a brand's site, and fill it in. The sign-in page has no link to it. If your application is accepted, you receive a link to sign your document and create your account.

### Accepting an invitation

1. Open the link received by e-mail. The **Activate your account** page appears.
2. Choose your password, then click **Activate my account**.
3. On the first screen that follows, accept the general terms (see below).

An invitation link expires, or is replaced if a new invitation is sent to you: the message **Invitation link no longer valid** then appears. Ask the person who invited you for a new invitation.

### Access awaiting approval

Some roles must be approved by the Direction. While no role is active, you can sign in and accept the terms, but you only see **My dashboard**, with a message, your profile and account security. You are told of the decision.

### Signing in afterwards

From the sign-in page, use your e-mail address and password, or **Sign in with a passkey** if you saved one, or Google if your account is linked to it.

If you think you should have access to Naia without having received an invitation, contact the person who should have invited you, or see [Need help?](./support).

## First sign-in

Each role page points here for your first day. In order:

1. **Activate your account** (invitation) or sign in with the credentials you received;
2. **Enter the code received by e-mail** if your role requires it (see [Two-factor authentication](#two-factor-authentication));
3. **Accept the general terms**;
4. **Sign your document** if one is sent to you (contract, agreement). It is in **My documents**, in your account menu: click your name at the bottom of the left menu, then **My documents**. An approved reseller also finds them under **Sales network > My contracts and entrusted brands**;
5. **Later**, when edPage group publishes a new version of a document you signed, Naia asks you to sign it again at your next sign-in, before going further.

Your payment method and details go in your profile (see [Payment details](#payment-details)).

## Your home page

After signing in, you land on your home page. You come back to it through the **Home** menu (for the Direction: **Home > My board**). It gathers:

- **This month** (Direction only): cash received, unpaid invoices, commissions to pay and open tickets;
- **My tasks**: what is waiting for an action from you, for instance your tasks in progress, expenses to approve, leaves to decide or tickets with no agent. A task past its due date is marked **Overdue**. Each line opens the screen where the action happens, and goes away by itself once the action is done, by you or by someone else;
- **Shortcuts**: up to six pages or creations useful to your role, for instance **New project** or **Deposit a document**. Some roles have none;
- **My alerts**: your five latest unread notifications. A click opens the page concerned and marks the notification as read;
- depending on your role, your recent projects, your billing due dates, your code and your commissions.

Independent sales agents, influence partners and approved resellers land in their own area, without this page.

## Finding your way in Naia

- The **menus** are on the left. A click on a menu opens its first page. You only see what is open to you.
- The **tabs**, at the top, are the sub-menus of the open menu.
- A **second row**, under the tabs, shows the pages of the sub-menu.
- With only one sub-menu, there are no tabs. With only one page, there is no second row.
- The **search**, at the top of the screen, finds a page: keys **Ctrl K** (**⌘K** on Mac).
- The **counters** on menus, tabs and pages show what is waiting for you.

In this guide, **Menu > Sub-menu > Page** gives the path. The sub-menu or the page is left out when you have only one.

## Requesting an expense {#requesting-an-expense}

Anyone working for edPage group can request an expense. External accounts (client, partner, authorised reseller, sales agent) and the training manager cannot.

**Where.** **Home > My expense requests**. The Unit manager, the cashier and Management use **Finance > Expenses and payments > Expenses**.

**The request.** Click **Request an expense**, then enter the beneficiary, amount, purpose and the **Unit concerned** (yours by default). If you have them, add the justification (**Details**), the **Budget post**, the **Milestone** and the supporting document. It gets a `DDE-YYYY-XXX` number. If the expense serves a validated or completed sales activity, name it under **Sales activity**: its payment counts in the actual cost of the activity.

**Who decides.**

- Your request goes to your **Unit manager** first: the line says **With the Unit manager**.
- They send it to Management or refuse it with a reason.
- They decide it alone only if the expense is planned in the budget, concerns their Unit and stays within the ceiling (25,000 FCFA to start with). Requests to the same beneficiary on the same day add up.
- An expense is planned in the budget when its post is in your Unit's annual budget, validated at the time of the request. Otherwise it is **Off budget**: Management decides. Validating or revising a budget later does not change requests already made.
- **Post overrun** marks a post whose expenses exceed what was planned; it blocks nothing.
- With no Unit, or no manager in your Unit, the request goes to Management.

You follow your requests on the same page and get a notification on the decision. An approved request stays **To pay**; it becomes **Ordered** once its payment order is prepared, then **Paid**. **Request (PDF)** gives the request to sign; **Expense sheet** appears once paid. As long as it is neither paid nor ordered, you can **Cancel the request**. You add supporting documents until approval; none can be removed afterwards.

### If you are a Unit manager {#unit-manager-expenses}

Your Unit's requests are in **My tasks** and in **Expenses**. On each line: **Send to the Direction**, **Reject** (reason required), and **Validate** when you can decide alone. Naia asks you to confirm. Your own requests go to Management. You do not pay an expense you decided.

### An expense already paid {#expense-already-paid}

For the Unit manager, the cashier and Management only. In the request, tick **Already paid (entered afterwards)**, then enter the **Payment date** and **Paid from**. Attach the supporting document, or tick the declaration of loss with **Your position** and **How it was lost**. Without one of the two, Naia refuses.

Enter it within 3 working days. Later it is still accepted, marked **Entered late**. Management decides. If you paid with **Personal funds**, the money is repaid to the person who advanced it. An expense paid with edPage's money cannot be cancelled while it waits for Management; once approved, only Management can cancel it, for instance a duplicate.

**If Management refuses** an expense paid with edPage's money, the amount must come back to the cash desk. The person named is notified and finds the amount on their **Expenses** page: due, paid back and left. You hand the money to the cashier, in one or several times, who records each sum. Naia takes nothing from your salary.

## Your Unit's budgets {#unit-budgets}

The Unit manager prepares them in **Finance > Budgets** and only sees those of their Unit. The Direction validates them.

- **New budget**: choose the **Type** (**Annual budget**, **Monthly budget** or **Activity budget**), then **Add a line** for each post and amount, for the whole year or for one month. **Save the draft**.
- **Import a CSV file**: columns `poste;mois;prevu`, separated by semicolons, amounts in FCFA without decimals. **Preview**, then **Take these N line(s)**. Nothing is saved before **Save the draft**.
- **Submit for validation** tells the Direction. **Edit the draft** after submitting withdraws it: submit again.
- A **Validated** budget no longer changes. **Revise** opens the next version; the previous one stays in force until the new one is validated. The **Versions** tab keeps them all. The list and the export show the amounts of the version in force and note the draft in progress in small print (**Version 2 in draft**).
- **Actual** figures come from the Caisse: your Unit's paid expenses, per post. A post spent with no line is marked **Off budget**, an expense with no post is on the **Unassigned** line.
- At 80% of an expense line, then on overrun, you and the Direction get an alert. Expenses remain possible.
- **Activity budget**: choose the **Annual budget line** (a validated annual budget is needed), the dates and the **Person in charge**. With the other validated activities, it cannot exceed that line. After the annual budget is revised, it takes the same line (post and month) of the version in force; if that line is gone, choose another before validation. Its actual figures are not tracked.
- **PDF** prints the budget with room to sign.

## Your Unit's leave {#unit-leave}

You ask for leave on **Staff > Leave**, **My leave** page. The request is decided by the manager of your Unit. Management decides instead for the leave of a Unit manager, or when the Unit has no active manager. If the manager is on approved leave that day, Management is told too and can decide. Nobody decides their own leave, except the only permanent member of Management. A request made before decisions by Unit keeps its decider (line manager, Human resources or Management).

A refusal needs a reason. You can cancel your request while it is pending; an approved leave is cancelled by Management only.

**Who is away in my Unit**, on the same page, shows the name and dates of the approved absences of the next two months, without the type, the reason or the balance. The Unit manager also sees the pending requests there.

**If you are a Unit manager**, the requests to decide are on your **Home** page and on **My leave**. You also follow the [arrivals and departures](./direction#arrivals-departures) of the people of your Unit, on **Staff > Arrivals and departures**: you open an arrival, mark the steps done and click **Close**. Management records the departures.

On **My leave**, you can also:

- **Enter a leave for my team**: choose the person, the type and the dates, then **Record the request**. It is recorded as "Pending": approve or refuse it next. You cannot enter your own leave this way, nor another Unit manager's;
- read **Leaves of my Unit**: choose a status or a period. The list shows each person's balance.

## General terms and your documents

At your first sign-in, and whenever a new version is published, Naia asks you to accept the **general terms**: read them, tick the box, then confirm. You can find them at any time in your account menu.

Your account menu also holds **My documents**: the documents edPage group sends you (contract, amendment, notice), their status, and the signed PDFs. To sign a document, open it, read it to the end, request the code sent by e-mail and enter it. You can also refuse it, giving a reason. A document not signed in time expires: ask for a new one.

## Account security

### Two-factor authentication

If your role requires it (administrator, Management, sales manager, cashier, HR manager, Unit manager), Naia asks you for a second code at every sign-in, after your password:

- **by default, a 6-digit code is sent to you by e-mail.** Enter it on the screen that appears. It's valid for 15 minutes and works once. After 5 wrong entries it is cancelled: ask for a new one. If you don't receive it, click **Send a new code** (at most once a minute) and check your spam folder;
- tick **Remember this device for 30 days** to stop receiving a code on this browser for 30 days. Don't do it on a shared computer;
- if you prefer, turn on an authenticator app (Google Authenticator, Microsoft Authenticator…) from **Settings > Security**: it gives you the code, and you no longer receive an e-mail.

For other accounts, two-factor authentication is optional but recommended: a reminder shows on your home page until it's on.

### Security settings

From **Settings > Security**, you can:

- change your password. Remembered devices are then forgotten, and you'll be asked for a code again;
- turn on two-factor authentication with an app, or add a passkey;
- see your **remembered devices** and forget one, for instance after using a computer that isn't yours;
- see your active sessions and sign out other devices.

From **Settings > My activity**, you find the actions you've done on Naia and your sign-ins.

### Payment details

If edPage group pays you (external contractor, referrer, independent sales agent, influence partner), save your preferred payment method (mobile money or transfer) and your number or account in your profile. This information is encrypted; the cashier reads it when paying you.

## Notifications and messaging

You're notified (bell icon at the top of the screen, and often by e-mail) at the steps that concern you: milestone reached, document to approve, invoice due, request to decide, deadline passed.

The bell shows your ten latest notifications. **See all notifications** opens the full list, newest first. You can:

- filter it: unread, topic (projects, finance, support…), period (7, 30 or 90 days);
- click a notification to open the page concerned. If the item has been deleted since, Naia tells you and leaves you on the list;
- **Mark all as read**.

**A notification left unopened is sent again.** If you do not open a notification shown only in Naia, it also reaches you by e-mail after 6 hours (this delay is a setting). The on-call alert and incidents on data do not wait. Sign-in codes and security messages are unchanged. Naia sends no message by WhatsApp today.

Each project also has built-in messaging to talk with the other participants without leaving Naia.

## Language

Naia is available in French and English. Once signed in, choose the language in your account menu (**Language**); on the sign-in page, the selector is at the top of the screen.

## Going further

- [Glossary](./glossaire): abbreviations and business words (CT-04, BCA, ERA, J+15…);
- [Need help?](./support): where to ask your question.
