# How ComputAll fits together

## Clients (companies)

A **client** is a company using ComputAll. Everything belongs to one. A person may work for several,
but the connector acts in exactly one: the one they picked when they connected (`whoami` shows it).
A client can have **sub-clients** (branches or companies it owns). Records of a sub-client are
visible from its parent, the same as in ComputAll. Records of an unrelated client are never visible.

## Jobs

A **job** is a piece of work for a customer: a roof, a project, a service. It has:

- a number (the job id), a description, and a **customer**;
- a **status**, a category, a region;
- key dates (contract, turned in, capped, last payment) and flags (priority, leaking, tarped, needs
  tarp);
- amounts (initial, revenue);
- **notes**: a running history written by staff, by automations, and sometimes copied from
  customers;
- **people on the job**: the customer's own person record, plus staff and contacts with a role
  (project manager, salesperson, and so on).

## People

A **person** is anyone with a record: a customer, a contact at an organization, an employee. A
person has a name, an email address, and whether they are active. A job's customer is often a
person; it can also be an organization.

Only people **on a job** (its customer, or one of its people) can receive an email drafted on that
job.

## Boards

**Boards** are task boards, like a kanban: columns (for example *To schedule → Scheduled → Done*)
holding **cards**. A card has a title, a description, a due date and assignees. "Create a task"
means a card on a board. A card can mention a job by number in its description.

## Email drafts

A **draft** made from Claude waits on the job. In ComputAll, the job's page shows "email drafts
waiting"; the person opens one, edits it in the composer, and sends it from the company address,
or discards it. Replies come back to the job.
