---
layout: doc
---

# Guide — Training

Keep the training catalogue, sessions and validations.

This guide is for the **training manager** and the **trainer**, internal or external. Not everyone has the same rights in **Training**:

- **catalogue, sessions, enrolments, attendance and validation**: the training manager, the administrator, Management and the sales manager;
- **role-play** of an independent sales agent: the training manager, the sales manager and Management (not the administrator);
- **quiz import** and attaching a question bank: the administrator and the training manager;
- **resellers' technical training** (CI-07): the administrator and the training manager.

The codes (CI-07…) are explained in the [glossary](./glossaire).

## Every day

**On Home**, the **Trainings to validate** group only appears for the **training manager**: the attendances to validate, oldest first. Other roles do not have this group and open **Training** directly.

**What only arrives as an alert**: an independent sales agent whose training is not validated 10 days after their account was created. It is an alert only: nothing is blocked.

**Every morning.** Open **Home**, then, in **Training**, **To validate** tab, record attendance of yesterday's sessions and validate the participants. Look at the role-plays waiting.

**Every month.** Check the upcoming sessions (seats, trainer), the attached question banks, the resellers' technical trainings to validate and the trainings to move to a new version.

## Catalogue and sessions

The **Training** page has three tabs: **To validate**, **Sessions** and **Catalogue**. It opens on **To validate** when enrolments are waiting, otherwise on **Sessions**. At the top of the page, **New course** and, for the administrator and the training manager, **Quiz**.

- Each training has a title, an audience (sales actors, external contractors and experts, clients, employees…), an optional brand, a duration and a format.
- In **Catalogue**, **Plan a session** creates its sessions: dates, place or video link, trainer and number of seats.
- **Add a material** uploads the training's materials. They're versioned and readable by participants.
- **Deactivate** removes a training from the active catalogue.
- The **Sessions** tab lists every training's sessions: the upcoming ones first, then the past ones.
- On an upcoming session, **Edit** changes its dates, place or video link, and **Cancel the session** calls it off with a reason (the same people as for planning). Those whose enrolment is still open are told. A cancelled session stays listed and takes no more enrolments; enrol the participants again in another session.

## Enrolments

- In **Catalogue**, **Enrol** adds an account, or a participant without an account, to the training, in a session or individually.
- Sales actors are enrolled automatically in the trainings of their role and brands.
- For the set-up session of an ERA or ELEIS client, attached to its deployment project, the client enrols their participants themselves from their customer area, within the number of seats.

## Messages to participants

On each enrolment, the person is told in Naia and by e-mail: training, dates, place or video link and materials to read. Without a session, the message says so. A participant without an account only gets the e-mail, without a link to Naia; without an e-mail address, they get nothing. Enrolling the same person twice makes no second enrolment and sends nothing more.

## Attendance and validation

In the **To validate** tab:

1. **Sign in** records the participant's attendance.
2. **Validate** (with the quiz score) or **Not validated** closes their enrolment. For independent sales agents, referrers and influence partners, the quiz is mandatory, with 80% correct answers.
3. A **certificate** of attendance or validation is issued on the letterhead.

Validation has effects elsewhere in Naia:

- a sales actor who has passed all their trainings gets their **code activated** and their brands opened. The independent sales agent must do so within 10 days of their account's creation (after that, only an alert is raised);
- an independent sales agent outside Togo can only declare a server preparation after passing a course marked **Habilitation: server preparation** (course setting);
- an external contractor can only join a first project after passing a "External contractors and experts" training.

## Online quiz

The quiz for independent sales agents (20 questions), referrers (10) and influence partners (10) is taken online, in **My training**. You prepare it in **Settings and access > Brands > Quizzes** (administrator; for the training manager, the **Settings and access** menu):

1. **Import** Management's JSON file. One bank is created per audience; importing the same version again changes nothing, and a new version is added without erasing past attempts.
2. Check that each training is **attached to its bank** (automatic for the referrer, influence partner and ERA sales agent trainings). A training with no imported bank is validated by hand, like the CI-07 technical training until a technical bank exists.
3. Upload the training course, the role-play grid and the technical training (PDF) as the training's **materials**.

For a training with an online quiz, the **Validate** button is gone: passing the quiz (80%) validates the training and activates the code. The participant takes the quiz from **My training**: **Take the quiz**, then **Start the quiz**, then **Send my answers**. If Management waives the quiz for a participant ("Waive the quiz and activate"), their enrolment shows "Quiz waived by the Direction". For an independent sales agent, the **role-play** is still to be validated (**Validate the role-play** button on the enrolment) by the trainer, the sales manager or Management; the code turns active when the quiz and the role-play are both validated, in either order.

Attempts are unlimited, with a wait after a fail: setting "Wait between two quiz attempts" (30 minutes).

## Resellers' technical training

On an approved reseller's file (**Sales & marketing > Reseller management**), **Brands and prices** tab, the administrator or the training manager validates, for each brand, the **technical training** (server preparation and set-up, called CI-07): a **Validate the training** button dates it and writes it to the audit log. It is the third step of the approval, with the contract signed and the entry fee collected. The reseller has no "My training" page.

## New version of a training

When a brand changes a lot, move the training to a new version with **Ask for a revalidation** (**Catalogue** tab): those who had passed it are enrolled again.

## Participant side

Each participant finds their trainings, sessions, materials and certificates in **My training** (**Sales network** menu); external contractors and experts find them in the **Staff** menu.
