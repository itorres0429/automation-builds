# Job intake for a concrete cutting company

The office fills in one form during a phone call. n8n saves the job and its services in Softr, puts it on the crew's calendar and emails the contact a confirmation.

**Video:** [Rebuilding a Client's Job Intake System with Claude Code and n8n](https://youtu.be/MsygFQ7C7jw)

It's based on a system I built for a real client, with the industry and details changed. Ironline Cutting & Coring, its contractors and their phone numbers are made up.

## The problem

One call can cover several services at the same site, and each service needs its own measurements. On paper, those details get lost between the call and the crew.

## How it works

```mermaid
flowchart LR
  A[Fillout form] --> B[Find contractor]
  B --> C[Prepare job]
  C --> D[Create job]
  D --> E[Create one record<br/>per service]
  E --> F[Crew calendar event]
  F --> G[Save event link on job]
  G --> H[Confirmation email]
```

- **One job, many services.** Each service gets its own record linked to the job, so a call can have any mix of them.
- **Services are saved before anything goes out.** If saving the job or its services fails, the workflow stops before the calendar event and the email.
- **Each service keeps only its own fields.** The form sends every field for every service, with the unused ones empty. The **Prepare job** node drops the empty ones.
- **Times are converted.** Fillout sends UTC; the calendar and email use Eastern time.

## What's here

| File | Use it for |
|---|---|
| [prompts/1-softr-job-services-table.md](prompts/1-softr-job-services-table.md) | Having Claude build the Job Services table |
| [prompts/2-fillout-forms.md](prompts/2-fillout-forms.md) | Building both forms with Fillout's form agent |
| [prompts/3-n8n-workflow.md](prompts/3-n8n-workflow.md) | Having Claude Code build the workflow |
| [n8n/job-intake.json](n8n/job-intake.json) | Importing the finished workflow instead |
| [seed/contractors.csv](seed/contractors.csv) | Sample contractors |

## Setup

You need accounts with n8n, Softr, Fillout and Google.

### 1. Softr database

Create a database called **Ironline** with these tables.

**Contractors:** Name (text), Office Phone (phone), Email (email). Add the rows from `seed/contractors.csv`.

**Jobs:**

| Field | Type |
|---|---|
| Job Name | Text |
| Job Number | Auto number |
| Job ID | Formula: `"IR-" & {Job Number}` |
| Contractor | Link to Contractors, one per job |
| Contact Name | Text |
| Contact Phone | Phone |
| Contact Email | Email |
| Site Address | Text |
| Start Time, End Time | Date and time |
| Estimated Hours | Number, 1 decimal place |
| Notes | Long text |
| Calendar Event | URL |

**Job Services:** use [prompt 1](prompts/1-softr-job-services-table.md).

### 2. Fillout forms

Follow [prompt 2](prompts/2-fillout-forms.md). Contractor names in the form must match Softr exactly.

### 3. Google Calendar

Create a calendar for the crew, such as **Ironline - Crew Schedule**.

### 4. n8n workflow

Either build it with Claude Code using [prompt 3](prompts/3-n8n-workflow.md), as in the video, or import the finished one:

1. In n8n, create an empty workflow and import `n8n/job-intake.json`. If n8n doesn't recognize the Fillout or Softr nodes, install `n8n-nodes-fillout` and `n8n-nodes-softr`.
2. Add your own Fillout, Softr, Google Calendar and Gmail credentials to the nodes.
3. Replace the placeholders. There are a lot, because Softr gives every field its own ID. With Claude Code connected to both Softr and n8n, this prompt does it:

   ```text
   My n8n workflow "Ironline - Job intake" has placeholders that start with
   YOUR_. Look up the matching database, table and field IDs in my Softr
   database "Ironline" and fill them in, including the ones inside the
   "Prepare job" code node. A placeholder names the table and the field:
   YOUR_JOBS_SITE_ADDRESS_FIELD is the Site Address field in the Jobs table.
   For my Fillout form and Google Calendar, ask me for the IDs. Change nothing
   else, don't publish it, and list anything you couldn't match.
   ```

4. Set the timezone in the workflow's settings, because importing the file doesn't bring it over. The video uses `America/New_York`. If yours is different, also change it in **Prepare job**, along with the "ET" at the end of `whenText`.
5. Change the company name in the email node.
6. Publish the workflow, then submit a test call with two services, using your own email as the contact. You should see one job with two linked services, a calendar event and an email.

## Known limits

This version handles the normal case:

- **No error handling.** If a step fails, the workflow doesn't alert anyone or undo the earlier steps. A job can be left in Softr without its services.
- **The contractor must already exist in Softr.** A name that doesn't match stops the workflow.
- **Rescheduling and canceling aren't covered.** Changing a job in Softr doesn't update the calendar.
- **Anyone with the form link can trigger it.** Each submission creates a job and sends an email to the address entered, so keep the link private.
