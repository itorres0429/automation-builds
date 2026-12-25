# Prompt 2: the Fillout forms

There are two forms: one for a single service, and the job form that includes it. Build the service form first, because the job form connects to it.

For each one, choose **New form**, then **Blank form**, and open the form agent inside the editor. "Build with AI in Zite" makes a whole app instead.

## Service form

```text
Create a form called "Ironline - Service".

First field: "Service type", a required dropdown with four options:
Core drilling, Wall sawing, Slab sawing, GPR scan.

Then show only the fields for the chosen service. Every field shown is required.

Core drilling:
- Hole diameter (in), number
- Depth (in), number
- Number of holes, whole number
- Core material, dropdown: Concrete, Reinforced concrete, Concrete block, Brick
- Seal needed, yes/no
- Pipe outside diameter (in), number, shown only when Seal needed is yes

Wall sawing:
- Wall thickness (in), number
- Opening width (in), number
- Opening height (in), number
- Wall material, dropdown: Concrete, Reinforced concrete, Concrete block, Brick

Slab sawing:
- Cut depth (in), number
- Linear feet, number

GPR scan:
- Scan area (sq ft), number

Keep it on one page.
```

Check that each field only shows for its own service type, then publish it.

## Job form

```text
Create a form called "Ironline - Job form". All fields are required except
Notes.

- Contractor, dropdown: Apex Builders, Northline Construction,
  Harbor Point Contractors, Ridgeway Build Co., Summit Mechanical
- Contact name, short text
- Contact phone, phone number
- Contact email, email
- Job site address, address
- Start date and time, date and time
- Estimated hours, number between 0.5 and 12
- Notes, long text, optional

Keep it on one page.
```

## Add the services by hand

1. Close the agent and drag a **Subform** field below Notes. Label it **Services**.
2. Set **Connected subform** to Ironline - Service, and **Main field** to Service type.
3. Under **Validation**, set **Require minimum submissions** to 1.
4. Publish the form.

Keep the field names as they are. The workflow finds each answer by its name.
