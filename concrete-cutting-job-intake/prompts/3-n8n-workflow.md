# Prompt 3: the n8n workflow

Connect Claude Code to n8n first, and create your Fillout, Softr, Google Calendar and Gmail credentials in n8n. Replace the names in square brackets with your own credential names.

## Step 1: catch one real call

```text
In my n8n instance, create a workflow called "Ironline - Job intake" that
starts whenever my Fillout form "Ironline - Job form" gets a submission. Use my
"[your Fillout credential]" credential; if you can't find it, stop and tell me
instead of using another one. Publish it.
```

Submit the form once. That gives Claude a real example to work from, so it doesn't have to guess the field names.

## Step 2: the full brief

```text
This is for Ironline Cutting & Coring, a concrete cutting company. Contractors
call the office to book jobs, and one call can cover several services at the
same site: core drilling, wall sawing, slab sawing, GPR scans. The office fills
in a Fillout form during the call. I want each submitted call to become a job
the crew can work from.

## What it receives

The "Ironline - Job intake" workflow has one execution with a real submission.
Use it as the sample. A few things about it:
- The contractor arrives as its name.
- "Services" is a list with one entry per service. Each entry has every service
  field, and the ones that don't apply to that service type are null.
- The start date and time is in UTC. The company is on Eastern time.

## What it needs to do

Keep building on that workflow.

1. Find the contractor in the Contractors table in Softr (database "Ironline")
   by name. Jobs link to contractors by record.
2. Create a job in the Jobs table with the contractor, the contact details, the
   site address, the start, the estimated hours, the end and the notes. The
   end is the start plus the estimated hours. Give it a job name built from
   the services and the contractor, like:
   6" Core x4 & 40 ft Slab Cut - Apex Builders
   Softr numbers each job itself, as Job ID (IR-1 and up), so don't write
   it; read it back.
3. Create one record in Job Services for each service, linked to the job, with
   that service's own fields filled in.
4. Create an event on the "Ironline - Crew Schedule" Google Calendar, Eastern
   time, from the start to the end. Title: the Job ID and the job name. In the
   description, everything the crew needs: the address, the contact, and each
   service's details.
5. Save the event's link on the job.
6. Email the contact from the form a short confirmation from Ironline Cutting
   & Coring, with the Job ID, the date and time, the address and the services.

Use the credentials "[your Softr credential]", "[your Google Calendar
credential]" and "[your Gmail credential]".

This workflow should be as simple as possible while still accomplishing its
goal. It only has to handle the normal case for now.

## What it sends back

Nothing to the form beyond accepting the submission. The result is the job and
its services in Softr, the calendar event and the email.

## How I'll know it's done

I'll submit a call with two services. I should see one job in Softr with two
linked services, each holding only its own fields, an event on the crew
calendar at the time I entered, and the confirmation email.

Plan it first and wait for my OK before building.
```

## Step 3: check the plan

Read the plan before you approve it. I had two follow-ups ready.

If the calendar event or email comes before the services are saved:

```text
Create the job services right after the job, before the calendar and the email,
so nothing goes out until the job is complete in Softr.
```

When the plan looks right:

```text
Go ahead, but test the Softr steps for real, not with pinned data.
```

In my practice run, Claude tested the Softr steps with saved sample data. The test passed, but the first real call failed.
