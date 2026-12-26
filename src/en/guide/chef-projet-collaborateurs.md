---
layout: doc
---

# Guide — Engineering and projects & Collaborators

Run and execute projects day to day.

This guide covers two closely related profiles: the **Engineering and projects** role, held by the project manager who runs a project end to end, and **Collaborators / Consultants** (7 job types), who carry out the technical work assigned to them.

First sign-in (code sent by e-mail, general terms, document to sign): see the [introduction](./introduction#first-sign-in). The abbreviations (RA, RP, CT-01, NEXTBOXX…) are in the [glossary](./glossaire).

## Every day

Open **Home**, under **My tasks**:

- **My ongoing tasks**: your tasks, overdue ones first;
- **Tasks of my projects coming due** (project manager): the tasks of your projects that are overdue or due within 2 days, whoever carries them;
- **Documents to validate** (project manager): the documents waiting on your projects;
- **Orders to validate** and **Projects without a manager**: what is waiting for Engineering and projects.

Watch your notifications (the bell): milestone reached, deliverable submitted, contractor invoice to validate, delay reported, reinforcement request handled.

Due dates: the day before a task's due date, the assignee gets a reminder; the day after, if the task isn't done, you and the assignee are told, once. Nothing is blocked automatically: it's up to you to move the date or follow up. A project blocked for non-payment raises no reminder and no alert.

## Part A — Engineering and projects (project manager)

### Orders {#commandes}

**Projects > Orders** lists the clients' orders: quote, amount (services and equipment), date, status (**Pending**, **Validated**, **Cancelled**) and project, with filters by status, client and period.

- A client signing a quote creates a validated order and its project.
- A quote marked accepted without an electronic signature gives a pending order, unless the quote signed on paper is attached. **Validate the order** creates the project; the project type is asked if missing.
- **New order** records an order without a quote; it stays pending until validated.
- Only Management cancels an order.

### Project stages {#etapes}

A project goes through **Framing**, **Offer**, **In progress**, **Delivered** then **Closed**. Management can cancel it (**Cancelled**) before delivery. A project born of an order starts at Framing, without a manager: **Appoint the manager**, on its page.

On the page, the **Move to offer**, **Start the project**, **Mark as delivered** and **Close the project** buttons move the project forward. While a document is missing, the button isn't there and the page lists what is needed, with a link:

| To move to  | You need                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------- |
| Offer       | the framing note (NC-01) validated                                                          |
| In progress | SP-01, SP-02 and DV-01 validated, and the order validated                                   |
| Delivered   | SP-03, MQ-01 and TR-01 validated                                                            |
| Closed      | LV-01 validated, and the completion certificate (or a delivery note) signed by both parties |

A document is only asked for if the project has it, except the certificate or delivery note at closure. **Reopen the project** or **Back to “In progress”** corrects a stage.

To close a delivered project, Support must also have accepted its handover (or the Direction must have waived it).

### Handover to Support and warranty {#handover}

Once a project is **Delivered**, its page shows the **Handover to Support**. Open it with **Open the handover**, or from **Projects > Projects > Handovers to Support**.

1. For **Access handed over**, **Documentation**, **Backup in place** and **Client training**, choose **Done** or **Not applicable**. For “Not applicable”, write why.
2. Fill in **Known points** (write “none” if there is nothing) and **Contact**.
3. **Save**, then **Transmit to Support**. The button appears once everything is filled in.

Support accepts the handover or **returns** it with a reason: complete it and transmit it again. If you reopen the project to “In progress”, the handover has to be done again.

**Warranty.** On the project page, **Record the warranty**: the start date and the duration in months written in the contract of the project. Naia suggests no duration: until it is recorded, the page shows **Warranty duration to record** and nobody is told when it ends. A month before the end, sales proposes the maintenance to the client.

Projects delivered before handovers started have neither a handover nor a warranty to record.

### Creating and running a project

- Create a project from **Projects > Projects**, with **New project**: client, project manager and **project type**. The chosen type pre-fills the phases and milestones of the matching methodology (eight types: Website / digital presence, Custom application or platform, Digital transformation consulting, Information systems architecture, Cloud & infrastructure, Cybersecurity, AI & data, Training).
- A project can also come from a Commercial pole request validated by the administrator, or, for a **deployment project**, from the first paid sale of ERA or ELEIS (it's then given to the deployment officer, and nothing is invoiced on it).
- Adjust the pre-filled phases and milestones if needed (rename, reorder, set each billable milestone's billing percentage) from the project page's **Milestones** tab.
- Each project carries a unique reference (e.g. `NAIA-0142`), which the poles use to refer to it.
- Build the team from the **Team** tab and assign tasks, including to external contractors. Specify how they're paid (flat fee, milestone percentage or daily rate). A partner can only join their first project after passing a "Partners and experts" training.
- If the administrator gave you the right, the **Invite** page (**Settings and access** menu) lets you invite an external contractor or a collaborator to Naia. You can only invite those two roles; without the right, the page doesn't appear.
- Need reinforcement? In the **Team** tab, **Request reinforcement**: describe the required profile (e.g. "Senior Vue developer") and add details if needed. The request goes to the HR manager; the person they pick joins the team, and you're notified.
- The Support and Commercial poles can report a development need on your project: it becomes a task, with a **Support** or **Commercial** badge showing its origin, and you're notified.
- Track overall progress with the **Gantt** view (by phase and milestone), at the bottom of the **Milestones** tab, or the **Kanban** view (by task status), in the **Tasks** tab.

### Task due dates and priorities

- When you add or edit a task, give it a **due date** (optional) and a **priority**: low, normal, high or urgent. It's normal by default. Only you, as project manager, and the administrator can change them: the assignee sees them but can't edit them.
- Each task's badges show its priority and due date: **Overdue**, **Due today**, **Due tomorrow** or the date. In the **Tasks** tab, filter by priority or by due date (overdue, within 2 days, no due date), in the list as in the Kanban.
- If a task is due before a task it depends on, a warning shows under the task. Nothing is blocked: it's up to you to adjust the dates.
- The day before the due date, the assignee gets a reminder. The day after the due date, if the task isn't done, you and the assignee are told it's overdue, once. Moving the due date or finishing the task closes the alert. A project blocked for non-payment raises no reminder and no alert.
- On your **Home** page, the **Tasks of my projects coming due** block lists your projects' tasks that are overdue or due within 2 days.

### Milestones and billing

- Give a milestone a **Planned date** (optional). If it isn't reached after that date, it shows as **Overdue** and the project manager gets a notice in Naia, once.
- When you validate a **non-billable** milestone, add a report visible to the client and, when useful, a demo link.
- Validating a **billable** milestone prepares its invoice, with the milestone's percentage. It goes to the client once Management has validated it. The first billable milestone gives the deposit, the last one the balance.
- An overdue invoice is flagged to you for information. Only an overdue payment reported by the cashier can lead to the project being blocked, on the decision of Management or the administrator: you can neither block nor unblock a project.
- On a project **blocked for non-payment**, tasks already started can finish, but no one can start a new task or validate a milestone until it's unblocked. You can still plan, talk and upload documents.

### External contractors and missions {#contractors}

**Projects > External contractors** has three pages: **Missions**, **Contractors** and **To regularize**.

- **Register a contractor** (**Contractors** page) opens the invitation of an account, if you have the right to invite. A contractor's file shows their contact details, framework contract, confidentiality agreement and missions; **Send the contracts** sends them.
- **Entrust a mission**: choose the contractor, the project (yours), the milestone or the whole project, the title and the pay. Their framework contract must be signed and their onboarding training validated. Adding a contractor from a project's **Team** tab also creates a mission.
- On the mission page: **Send the mission sheet**, then, once signed, **Start the mission** (you or the contractor) and **Mark as delivered**. The delivery sets the payment due date and closes the contractor's access to the project through this mission. **Take up the mission again** undoes a delivery while no invoice is validated. **Cancel the mission** asks for a reason.
- **Set the amount** corrects the total while no invoice is deposited. A lump sum written on a sent sheet is not changed.
- You only give a task to a contractor with a mission under way on the project (or one assigned there earlier).
- The Direction or the administrator can **Suspend**, **Reactivate** or **End the collaboration**. A suspended or ended contractor reaches no project.
- **To regularize** lists the contractors and missions under way that lack something (mission, contract, signed sheet, amount), with what to do. Nothing is cut off for them.

### Contractor invoices

When an external contractor uploads their invoice (mission page, or the project's **Billing** tab, **Contractor payments** section), check it and validate it. A mission invoice is only validated once the mission is delivered. Validation creates a payment order in the Cash module; the invoice switches to "paid" on its own once the cashier has paid the order. The partner can withdraw their invoice until it's validated; after that, it's the payment order that gets cancelled.

### Reports, signatures and contractor contracts

- In the **Documents** tab, **Reports** section, create a report from one of the 12 templates (RA-01 to RA-04, RP-01 to RP-08): the sections are pre-filled, you complete them, then send it for signature. The client and edPage sign with a code; each document gets a number (RAI for an RA, RAP for an RP).
- In the **Documents** tab, **Project documents** section, write the edPage-ICO documents (edPage group's standard project documents) from a template: framing note, functional specification, technical specification, content proposal, mock-ups, developer guide, test plan, operations file. A draft has no number, and neither does the **PDF preview**. **Issue** gives the number (NDC, CDC, STE, PCN, MQE, GDV, CRT, DEX) and freezes the text; a **new version** keeps the number (1.1, 1.2…).
- An issued edPage-ICO document also has its row among the **project documents** (number and model, an « edPage-ICO » mention, no file copied). A file filed under that number joins it; archive documents brought into Naia are internal until the Direction shares them.
- The client validates the framing note, the functional specification, the content proposal and the mock-ups by signing with a code. The other documents are validated in Naia (**Validate** button) by you or the administrator. The technical specification and the developer guide are internal by default: the client does not see them unless you open them when issuing.
- On an issued test plan, **Create the test report from this plan** prepares the RP-02 report with the test cases.
- Project documents are numbered PF (pro forma), AVT (amendment), ATT (certificate, created when the project closes); new projects are PRJ-YYYY-NNN. Numbers already issued are kept.
- Before adding an external contractor to a project, they must have signed the **framework contract (CT-01)** and the **confidentiality agreement (CT-02)**: the **Team** tab offers to send them. Then send the **mission sheet (CT-03)** (scope, dates, expenses, conditions): their mission does not start until they sign it. The refusal message always names the missing document.

### Deposit and classify a document

**Documents > Archives > Search** finds the documents you can already open, **Documents > Templates** lists the models and **Documents > Procedure manual** shows the manual ([details](./administrateur#documents-search)).

**Documents > Archives** (**Deposit**, **Received documents**) files the documents received: Naia reads the file and proposes the project, the series, the issue number, the folder and the confidentiality; you correct and **validate**. You see what you deposited and what is proposed or filed on your projects, and you only file on your own projects. A version older than the one already filed needs an explicit confirmation. **Sharing with the client** is done by the Direction or the administrator: until a document is shared, the client does not see it (your project's **Documents** page says "Not shared yet"). Documents deposited from the project page stay in your hands: a deliverable or a report is visible to the client so they can approve it, the other types are internal.

**Documents > Codification register** holds the off-Naia documents: the list of reference sheets of the documents Naia does not store (communication, competitions, sessions, events): search by code, create and edit (traced). When reading a file, Naia **warns** you (without blocking) if a communication document contains "edPage group", the RCCM or the NIF, or if an internal document lacks the word "Confidentiel". A document dated before 2026 gets an **ANT-YYYY-NNN** number at the validation; check the **Document date** Naia read.

### Amendments and closing

- Request an amendment from the **Billing** tab, **Amendments** section, if the project's scope, timeline or budget must change. The administrator prepares the document, which the client signs; the budget impact only applies once the amendment is signed.
- When the project moves to **Delivered**, the completion certificate is prepared.
- When closing the project, tick its possible **NextBoxx** eligibility and add a free note if the project can serve as a real case for trainings.

## Tickets at the N2 {#tickets-n2}

The **Support and operations** menu shows you the tickets Support has escalated to the **N2**, and only those. You are told in Naia and by e-mail. Read the **Treatment report**, take the ticket in charge and answer the requester or add an internal note. If it is not Engineering’s matter, **Send back to the N1** with a note.

A **P1** does not close without an **incident report**, due 5 business days after the resolution: **File the incident report**.

## Access inventory {#access}

**Support and operations > Access** lists who has access to what. You can **Add an access** and **Remove** one. Every quarter, Engineering checks that each access is still justified: **Mark as reviewed**. A reminder arrives in Naia at the start of the quarter. **Write no password, key or token**: Naia refuses a text that looks like one. See the [Support team guide](./equipe-support#access).

## Part B — Collaborators / Consultants

The flow is the same whatever your job (Digital transformation consultant, Developer, IS architect, Cloud & infrastructure expert, Cybersecurity expert, AI & data expert, Trainer): only the expected deliverable changes.

### Your assignments

- View the tasks assigned to you, across all projects, from **Projects > Milestones and tasks** or a project's **Tasks** tab.
- Update their progress from **My Tasks**: **Start** a task to do, **Finish** a task in progress, **Reopen** a finished task. A task can only start after the tasks it depends on, and not on a project blocked for non-payment.
- With **Time spent**, enter the total hours spent on the task since it began, in quarter hours (1.25 for 1 h 15). Upload your deliverables from the task's page.
- **My Tasks** puts overdue tasks first, then sorts them by due date and priority. The project manager sets the due date and priority. You get a reminder the day before each due date, and an alert if it passes.
- Talk with the project manager and, depending on the context, with the client, through the project's messaging.

### Your file

If you're an edPage group employee, the **Staff** menu (**My HR file** and **My leave** pages) gives you access to your file, your leaves and your payslips (see the [Human resources guide](./ressources-humaines#part-b-employee)).

## Client records (Engineering and projects)

**Clients and contracts > Clients**: you read a client's record and those of its projects you may open. You do not change it.

The **Documents** tab of a record gathers the documents of the client and of their projects, in their latest version. Everyone sees only those their account can already open. Restricted documents (identity papers, articles of association) are not listed there.

## Client contracts {#contracts}

**Clients and contracts > Contracts and appendices**: you see a client's contracts, their status and their dates, without the amounts or the text.
