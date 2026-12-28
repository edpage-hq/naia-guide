---
layout: doc
---

# Guide — Cashier

Keep the Cash module: collect payments, issue receipts, pay, close.

The Cash module is edPage group's cash journal, in FCFA, split across several cash desks: head-office cash, mobile money, bank, NEXTBOXX (Kura account) and SEDVER. The cashier records, Management validates and reads everything. Two-factor authentication is mandatory for you (see [Account security](./introduction#two-factor-authentication)). The acronyms on this page (BCA, Kura, WHMCS, SYSCOHADA…) are explained in the [glossary](./glossaire).

## Every day

**On Home** ("My tasks" block), four groups: **Expenses to order or pay** (approved requests whose order is still to prepare, and payroll charges to pay), **Payment orders to settle** (validated and due) and **Bank transfers to confirm** (transfers declared by clients) and **Milestones awaiting a payment status** (see [Milestone payment status](#milestone-status)).

**What Naia does by itself.** A payment order leaves its pause and becomes ready, checked every 5 minutes; held commissions are released every morning around 6 am; reminders before the due date and follow-ups after it go out every day at 8 am. **What only arrives by notification**: the alert for a released commission order still unpaid at the end of its due day, the alert for an unpaid licence balance 15 days after its date, and the reminder and alert of a reseller paying in two installments.

**Every morning.** Open **Home**: confirm the transfers after checking the statement, prepare the orders of the approved expenses, pay the validated orders, then look at the **Suspense account**. **Every evening**: count the cash and record its **closing**.

**Every month.** Run the month's **cash statement** (PDF and Excel) and the journal; check **Unpaid and due**; check the NEXTBOXX instalments and their daily reconciliations; hand the **SYSCOHADA accounting** export (CSV or Excel) to the accountant.

## Principles

- A cash desk's balance is the sum of its journal: inflows minus outflows. It starts from the **opening balance**, entered and validated by Management.
- **No line is ever edited or deleted.** An error is corrected by a **reverse entry**, with its reason, only once per line. The corrected line stays visible, struck through.
- **Whoever validates doesn't pay**: you can't pay an expense or an order you validated.

## Collecting a payment

From a cash desk's page (**Finance > Cash desk > Cash desk**), **Collect** a payment: amount, method, date, reference (transaction, Kura receipt…), and what it pays. The **method** list shows the active payment means that Management has defined:

- an open project invoice: it switches to "paid" once settled;
- a sent proposal;
- a **reseller's entry fee** (purpose "Reseller entry fee", then the reseller's brand): it is paid in one payment, in full, at the amount of the price list in force for its formula, and ticks the matching step of its approval;
- a **reseller's maintenance due** (purpose "Reseller maintenance", then the institution and its date): it is paid in one payment and for the **exact amount**; the payment restores the maintenance if it was cut off;
- a **reseller's activation order** (purpose "Activation order", then the `BCA-…` activation order form sent for payment): it is paid in one payment and for the **exact amount** of the form; the receipt turns the order to "paid" and starts the 5-working-day activation delay;
- another income (licence, subscription, maintenance, hosting, services, NEXTBOXX instalment, SEDVER order…), with the payer's name.

**Reference and supporting document.** For a bank transfer or a mobile money payment, the transaction reference and the **Supporting document** are mandatory (PDF, JPG or PNG, 10 MB at most). For cash, the document is optional. An online payment confirmed by PayGate needs none. A supporting document is never deleted once the collection is validated; open it from the journal with the **Supporting document** link.

**Duplicate.** If the same file, the same reference, or the same client with the same amount on the same day already exists, Naia tells you. **Open the collection it looks like**, then, if it is not a duplicate, tick **It is not a duplicate: record it anyway** and submit again.

**Partial payment and overpayment.** After a partial payment, the receipt states what remains due. If the client pays more than what is left on an invoice or a proposal, the excess becomes a **client credit**. Under **Client credits**, **Use the credit** pays another invoice or proposal of the same client, in the same currency: no new money enters the cash desk. A reseller's entry fee, activation order and maintenance are always paid at the requested amount.

Each identified payment gets its **receipt** (`REC-AAAA-XXX`), sent as a PDF to the payer whose address is known. It can be resent from the journal, unless cancelled. Clients and the network share the same series. Each collection also has its **revenue slip** (`RCT-AAAA-XXX`), which you download from the journal.

**Cancelling a collection.** On the journal line, **Cancel the collection**, with the reason. Naia writes the reverse entry, the payment becomes "Cancelled", the invoice is due again, the related commissions and SEDVER Connect credits are taken back and Management is alerted. Nothing is deleted: the receipt keeps its number and prints as "cancelled". If the collection had created a client credit, that credit is cancelled, with the payments made with it. Cancelling is refused if a refund is asked or made on this payment. For a reseller, it does not undo the effects of the payment (order paid or activated, entry fee, maintenance): tell Management.

**Suspense account**: a payment no one can identify yet enters the journal without a receipt. Allocate it as soon as you know what it pays; the receipt is then issued.

**Client transfers**: a client who declares a transfer attaches its proof. Check it on the statement; if a pending transfer has no reference or supporting document, enter them before validating. Then validate (the receipt is issued in the Bank desk, or the one you choose) or refuse with a reason, which the client sees.

## Quotes, invoices and credit notes {#billing}

Under **Finance > Billing**:

- **Quotes**, **Proforma invoices**, **Invoices**, **Delivery notes** and **Credit notes**: you prepare them, **Management validates them**. A draft has no number and can be edited or deleted. Validation gives the number and freezes the document. **New quote** and **New invoice** are also in the shortcuts.
- **Sending**: on a validated document, **Mark as sent** records that it went to the client. The client only sees an invoice once it is sent. Only a validated invoice takes a payment.
- **Answer to a quote**: on a validated quote, **Mark accepted** or **Mark refused**.
- **Next document**, with nothing typed again: **Create the pro forma**, **Create the invoice**, **Convert to invoice** or **Generate delivery note**.
- **Milestone invoices**: when a milestone is validated, Naia prepares the invoice as a draft.
- **Correcting**: a validated invoice is corrected with a **credit note**, validated by Management.

You do not open the pages of projects that are not yours. For a project, ask Management.

## Budgets {#budgets}

In **Finance > Budgets**, you read every budget, its actual figures and its PDF, without changing them. Actual figures come from your entries: an expense with no post appears on the **Unassigned** line.

## Expenses

In **Finance > Expenses and payments > Expenses**, you see every request. The **All Units**, date and amount filters narrow the list.

- You can request an expense like anyone else (see [Requesting an expense](./introduction#requesting-an-expense)) or enter an [expense already paid](./introduction#expense-already-paid).
- The request goes to the Unit manager, then to Management. Social charges and taxes prepared by the payroll are decided by Management.
- Once approved (**To pay** tab), click **Prepare the payment order**: choose the **Method** (cash, bank transfer or mobile money; Naia suggests the one the supplier or the person to repay prefers, and tells you if you pick another) and the **Payable on** date, then **Prepare the order**. The request becomes **Ordered**; Management validates the order, which you then pay in **Payment orders**.
- Social charges and taxes prepared by the payroll are paid directly with **Pay**.
- Once paid, the **Expense sheet** (`DEP-YYYY-XXX`) is available as PDF.
- For an expense already paid from the cash desk, the bank or mobile money, the **Date** proposed when paying the order is that of the real payment. If the desk is closed after that date, Naia says so: date it after the closing.
- An advance paid from personal funds is repaid to the person who advanced it: preparing the order creates its refund document (`RMB`).
- You do not pay an expense you decided, nor the repayment of your own advance.

### A refused expense to pay back {#refused-expense-to-pay-back}

When Management refuses an expense already paid with edPage's money, it names the person who pays it back. The **To pay back** tab gathers these amounts (`RGR-YYYY-XXX`).

1. When the person hands you money, click **Record a sum**: amount, account receiving it, method and date.
2. For the first sum, answer **Is this money going out already in the journal?** Answer **Yes, it is already there** if a closing recorded it as a discrepancy. Otherwise choose **No: write it now** and the **Account the money left**: Naia writes the money going out and coming in.
3. Several sums are possible, never above what is left. Once all is returned, the amount becomes **Paid back**.

You do not record your own sums. A mistake is corrected by the reverse entry, from the journal: the amount is owed again. These lines count neither as income nor as expense in the reports.

**Attach a supporting document** adds a file, at the request, at payment or afterwards. None is replaced. A file already attached elsewhere is flagged: confirm to record it. An expense paid without a document is flagged.

## Payment orders

**Payment orders** (`OPA-YYYY-XXX`, **Finance > Expenses and payments > Payment orders**) gather everything to pay: expenses, commissions, salaries, contractors and refunds. Older orders keep their `OP` number. Filter by **Status**, **Subject** and "payable" date.

- Commission, contractor and salary orders are created on their own and stay paused for the control delay. The order of an expense, which you prepare, waits for Management to validate it. That of a refund follows its approval, then the pause.
- On the due date of a contractor mission delivered and not yet paid, you receive the **Contractor payment to make** notice. **Projects > External contractors** lists the missions and their due dates. The mission becomes "Paid" when its order is paid; until the invoice is deposited and validated, there is no order.
- An order **Validated, to pay** is paid with **Pay**, from its "payable on" date, once only. When the order carries a method, that is the method. The beneficiary's preferred method and details are shown.
- For an expense or a refund paid by bank transfer or mobile money, enter the **Payment reference** and attach the **Proof of payment**: both are required.
- **Payment order (PDF)** gives the order to sign.
- If the account does not hold enough, the order waits and Management is alerted.
- A reverse entry on the payment makes the order payable again.

### Commissions paid on collection

After the switchover date, each client payment creates **one payment order per commission line** (due within 3 working days). For these orders only **Mobile Money** and **bank transfer** are offered, never cash. Orders of a _held_ or _suspended_ line do not show as ready.

- From a payment's sheet (the "Payment sheet" link in the cash register), record the **client's written dispute**: date received, reason and an optional attachment. Unpaid lines and orders are suspended. **Lifting** the dispute (with the decision) restores them.
- A dispute received after payment has no effect on commissions.
- The beneficiary's disbursement receipt details the gross commission, withholding, take-backs deducted and the original payment.
- A **released** commission order (due on working day 3) that is **still unpaid** at the end of its due day raises an **alert** for the Cashier and the Direction, once per order; it closes when the order is paid.
- When a **member** contests a commission payment, **Management** decides; you have nothing to rule on. A **complement** that is decided arrives as a new order, to be paid like the others; the payment already made is never changed.

### Preparing commissions {#preparing-commissions}

Once Management has set the date of the commission validation, lines created from that date no longer get an automatic order: you prepare them. They appear in your tasks (**Commissions to prepare**) the day they are created.

1. Open **Finance > Commissions > Sales**, state filter **Pending**.
2. Tick one or several lines, then **Prepare**: the window shows each beneficiary, each amount and the total.
3. The line becomes **Prepared** and Management is told. After it is validated (**Validated**), pay the order from its “payable on” date.

- Naia refuses the whole batch if one line cannot be prepared (code paused or not active, no signed contract, written dispute) or if it is your own commission.
- An order refused by Management, or cancelled, sends the line back to **Pending**.
- You are alerted if a line is not validated the day before it is due, and again if it is not paid when due.

**Project commissions.** Same steps under **Finance > Commissions > Projects**, with no date to set: tick, **Prepare**, then pay once Management has validated. A line is blocked, with its reason, without a signed referral contract, if the client disputes the payment in writing, or if the project is not in FCFA.

## Milestone payment status {#milestone-status}

When a billable milestone is validated on a project, you're notified in the app and by e-mail. The **Finance > Billing > Unpaid invoices** page lists, under **Signalled billable milestones**, the milestones to follow with their signalled amount. For each one, choose the **Payment status** (**Up to date** or **Overdue**), then **Save the status**.

- A milestone stays in the list until it is **up to date**: you can report it overdue, then back up to date.
- **Overdue** warns Management, who decides whether to block the project. Nothing is blocked automatically.
- Collecting the milestone's invoice in full marks it up to date by itself.
- Management sees the list without being able to change it.

## Licence paid in two installments

For an ERA licence paid in two installments (60% then 40%), collect each installment as a payment of the proposal. The balance is not chased by the usual reminders: Naia handles it.

- **7 days before** the balance date, the client receives a reminder.
- **On the day the balance is paid**, Naia issues the final key, revokes the provisional key and puts the installation back in service if it had gone read only.
- **15 days after the balance date without payment**, the provisional key expires and the installation goes read only. You (and Management) receive **one alert**; collecting the balance lifts everything.
- Each installment collected gives its own commission, paid under the usual rule; if the school contests an installment in writing, record the dispute on the payment: the commission is suspended, then paid once it is settled.

## Reseller paying in two installments

When the Direction has accepted the two installments of a reseller (BCA or entry fee), the Cash desk expects **the first installment** (60%), then **the balance** (40%): the amount must be exact. As long as the Direction has not accepted, or if it refused, only the full price is accepted. The reminder 7 days before the due date (J-7) and the alert 15 days after it (J+15) reach you (as well as the reseller, the sales manager and the Direction); collecting the balance restores what the non-payment had suspended.

## Transfers and closings {#transfers-and-closings}

- **Transfer between cash desks**: request it (from and to desks, amount, reason and, if you have it, **Bank or mobile money reference**); Management validates it. You can cancel your request until it's validated. Once validated it gets its number: **APP** for a supply to a cash desk holding cash, **VRB** for a payment into another account. Click the number for the PDF. A transfer is neither income nor an expense.
- **Close the account**: for a cash account, enter the **number of each note and coin** (cash count); for the other accounts, the **Statement balance**. Naia compares it with the journal's balance; a gap must be explained. Management **validates the closing** or sends it back to you with a reason. Once validated, no line dated before the count can be written in that account any more: an error is corrected by a reverse entry, dated after. The **ARC** number opens the PDF to sign.

## Journal of an account {#journal}

On an account's page, each line shows its document and the **balance** after it. Filter by dates and by type; **Journal (PDF)** prints the period set by the dates (today without any), numbered **JC**. The type filter does not change the PDF.

## Outflows to record {#outflows}

The **Cash desk** page lists the **Outflows to record**: validated orders and validated payroll charges. **Pay** opens the page where you settle them. No outflow is entered freely.

## Suppliers {#suppliers}

**Finance > Expenses and payments > Suppliers** lists the invoices received (`EFF-YYYY-XXX`) and the supplier records, kept by Management (**Invoices** and **Records** tabs). The document of an invoice can also be opened from its expense request and its payment order. You see the account or mobile money numbers there.

- On an invoice **To pay**, **Request payment** creates the expense request in FCFA. It follows the usual decision, then its order. The invoice becomes **Paid** when the expense is.
- **Statement of invoices to pay (PDF)** gives the list to pay and its total.

**Finance > Expenses and payments > Contractors** shows, for each mission, the agreed amount, what is **paid** and what is **still owed**, with a total per contractor. Filter by contractor, by project or on **Still owed**. Only a paid invoice counts as paid; a cancelled payment goes back to what is owed. An amount not fixed yet shows **To be set** and is left out of the totals. Payments still go through **Payment orders**. Management may withhold an amount from a validated invoice: the order then carries the rest only. If the amount changes while your page is open, Naia refuses the payment and gives you the new amount.

## Declaration of loss {#declaration-of-loss}

A supporting document is lost? **Cash desk > Declarations of loss**, then **Declare a loss**: who declares it and their function, the subject, the payment date, how it was lost and, if you have them, the beneficiary, the amount, how it was paid, another proof and the paid expense. The declaration (**DPJ**) goes to Management; print its PDF for the signatures. It cannot be changed, moves no money, and an expense has only one.

## SEDVER Connect credits {#sedver-connect-credits}

**Finance > Billing > SEDVER Connect credits** follows, client by client, the **WhatsApp codes** and the **SMS**. The two balances are never added up.

- **Add credits**: choose the **Invoice line**, the **Type** and the **Number of credits**. Only **SEDVER Connect** invoices collected in full are offered, and a line is credited only once. Naia sends nothing to SEDVER: make the credit on SEDVER too.
- **Cancelling a collection**: if the invoice is no longer paid in full, the credits are taken back. A balance can then turn negative; you and Management are told.
- **Record a balance read**: Naia does not receive consumption. Enter the balance read on SEDVER; it replaces the computed balance.
- **Alert threshold**: per client and type. The client is marked **Low stock** when the balance reaches the threshold. No threshold, no alert.
- **Monthly follow-up**: choose the **Month** and the **Type**, then **Export the follow-up** (PDF numbered **SCR**). Consumption only shows if a balance was read during the month.

## Refunds

In **Finance > Cash desk > Refunds**, click **Request a refund** and choose the **Type**: **Client payment** (all or part of a confirmed payment) or **Client credit** (in FCFA), with the amount, reason and beneficiary. Management approves or refuses; approval creates a payment order. For a payment, the credit note is issued when the order is paid and the commission calculated on that payment is taken back. For a credit, the amount leaves the credit at approval and returns to it if the order is cancelled.

The refund of a **Member’s advance** appears by itself when you prepare the order of the expense. Each document has an `RMB` number and a **Refund sheet (PDF)**.

NEXTBOXX and SEDVER (WHMCS) refund in Kura and in WHMCS, and Naia records it.

## Client statements and reminders {#statements-and-reminders}

The **Finance > Billing > Client statements and reminders** page has three tabs.

- **Clients**: what each client owes, with **Overdue invoices**, **Amount due** and **Last reminder**. The **Age** filter keeps delays of 30, 60 or 90 days or more.
- **Statements**: the statements drawn up. **PDF** downloads one, **Send** e-mails it to the client.
- **Reminders**: the reminders sent, with the invoice, the level, the channel and the letter, if any.

**Generate statement**: choose the **Client** and the **From** and **To** dates. The statement gets an RLV number and no longer changes.

**Suspend reminders**: a **Reason** is required. The client gets no reminder until **Resume reminders**. SEDVER renewals, reseller maintenance and the expiry of a key are not suspended.

Naia does not remind an invoice that is paid, cancelled, covered by a credit note, or has a disputed payment. An establishment equipped by a reseller receives nothing from edPage: the reminder goes to the reseller.

## Bank and mobile money reconciliation {#reconciliation}

Each month, in **Finances > Financial statements > Reconciliation**, you set the bank and mobile money statement against the Cash module. Importing a statement writes nothing in the Cash journal.

1. **Reconcile a month**: choose the account and the month. The months of an account follow one another.
2. Give the **Statement balance at the end of the month** and its number, then **Save**.
3. Add the statement lines. Choose the file (CSV or Excel `.xlsx`, 2 MB and 2,000 lines at most), say what each column holds, then **Import**. You can also **Add a line** by hand. Importing the same statement again adds nothing. If a line cannot be read, nothing is imported and Naia names it.
4. Naia proposes matches (same reference, or same amount within 3 days). Untick what does not fit, then **Confirm**. Otherwise, **Match** lets you tick the entries that add up to the line yourself; **Unmatch** undoes it.
5. For bank or mobile money charges, **Record the fee**: attach the supporting document and **Request the expense**. The expense follows the usual approval and enters the Cash module only when the order is paid.
6. A receipt on the statement that Naia lacks is recorded in the Cash module, like any receipt.
7. **Mark as reconciled** when you are done. Naia tells you how many proposed matches you have not confirmed, without stopping you. If the gap is not zero, explain it.

The Direction then validates it, once the month is over. Until then, any change sets the reconciliation back to “Open”. Once validated, it no longer changes. **PDF** gives the printout to sign. What is not matched is carried to the next month.

## Follow-up

- **Finance > Billing > Unpaid invoices**: everything owed, with the reminders sent. Naia sends reminders before the due date and follow-ups after it on its own, every day at 8 am.
- **Finance > Financial statements** (cash statements): for a period and a desk (or all), opening and closing balances, inflows and outflows by nature and by method, income by brand and by client, expenses by type, commissions to pay and unpaid items. The statement exports to PDF and Excel, the journal to PDF, Excel and CSV, and, in **Reports**, the **SYSCOHADA accounting (CSV)** and **SYSCOHADA accounting (Excel)** exports are for the accountant.
- **Finance > Cash desk > NEXTBOXX** (Kura): the instalments paid in Kura, with their source: "Read in Kura" or "Manual entry". Until the reading of Kura is connected (the page header says so), enter each instalment by hand, with the Kura receipt reference; once connected, Naia reads Kura every hour. An instalment entered by hand is not reversed from the journal: it is corrected here, with **Correct**: "Refunded in Kura" (with the refunded amount) or "Cancelled in Kura". An instalment read from Kura is not corrected in Naia, not even from the journal: Kura corrects it itself. If Kura sends an instalment already entered by hand, with the same receipt reference, it is counted once, at Kura's amount.
- **Finance > Commissions** (sales commissions): read-only.

## Client records {#client-records}

**Clients and contracts > Clients**: one record per client. You create and edit records, with their **Purchases by brand**, **Invoices and balance** and **Due dates** tabs. With Management, you merge duplicates from the **Duplicates** tab: follow [the steps](./direction#merge-records), and read the list of accounts that will have access before confirming.

## Client contracts {#contracts}

**Clients and contracts > Contracts and appendices** lists the contracts: number, type, client, dates (including “Drawn up on”) and status.

1. **Draw up a contract** (or the same button on the **Contracts** tab of a record): choose the client and the type (ERA licence contract or ELEIS contract). The record must be complete: Naia names the missing fields. Fill in what the model asks for, then tick the lines of the order form, or take them from a sent proposal. Click **Draw up the contract**.
2. Management must first [authorise the draft text](./direction#contracts).
3. **Send for signature**: the client's accounts are told. Without an account, give them the PDF.
4. Signed on paper: **Archive the signed copy** (PDF and signature date).

A signed contract no longer changes: **Draw up an amendment** (your text and its effective date), which Management authorises before it is sent. **Record a notice** keeps a non-renewal or a formal notice. Before signature: **Record a refusal** or **Close without follow-up**. When a client refuses, Management and Administration (finance) are told, with the reason. Once a contract has ended, its unsigned amendments can only be closed without follow-up. If the record changes or is merged after the contract was drawn up, close it and draw up a new one.

Generation is refused when the price grid lacks a price of the order form, when a line is not at its catalogue price (promotion), or when a price or rate differs from what the model writes. Payment in two instalments exists for ERA only, when it is open.

## Staff contracts {#staff-contracts}

Finance prepares, sends and archives the staff contracts on **Staff > Contracts**, and reads the pay they carry. The Direction validates them before they are sent. See the [Human resources guide](./ressources-humaines#contracts).

## Client due dates {#echeances}

**Clients and contracts > Due dates and reminders** lists maintenance, ELEIS cloud subscriptions, free accesses, SEDVER renewals and installments. Filter by type, period, status, brand, or **To invoice**. Each amount is that of the due date shown only.

- **Invoice**: on a due date, then **Prepare the invoice**. The invoice stays a draft until the Direction validates it. For maintenance, past years not yet invoiced go on the same invoice.
- **Record the non-renewal**: when the client does not renew the maintenance, with the reason. The record becomes “Without maintenance”; it goes back to “Client” on payment.
- **Record the go-live**: a signed contract without a date appears under **Contracts without a go-live date**. Nothing is worked out before.
- **Record a free access**: ERA Admissions or ELEIS CRM, with the day it was opened. **Record a renewal request** extends it by one year, up to three months after its end.

The amounts of a signed contract are those of the order form. Without a contract, they come from the catalogue price; “Price missing from the grid” prevents invoicing.

A past date shows **To invoice**, **Invoice to validate**, then **Invoice to send** once the invoice is validated: you send it, like other invoices. **Past due** is for what Naia does not invoice itself (installment, a reseller's maintenance, free access). Delays are counted from the payment date of the invoice when it is later than the due date.
