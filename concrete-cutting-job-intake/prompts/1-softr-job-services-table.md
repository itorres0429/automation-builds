# Prompt 1: the Job Services table

Create the Contractors and Jobs tables first ([setup](../README.md#1-softr-database)). Then connect Claude Code to Softr's MCP server (`https://mcp.softr.io/mcp`) and paste this.

```text
In my Softr workspace, the Ironline database has a Contractors table and a
Jobs table. Add a table called "Job Services": one record per service on a
job, so a job with three services has three records.

Fields:
- Service, text, the primary field (for example: 6" Core x4)
- Job, link to Jobs, one job per service
- Service Type, single select: Core drilling, Wall sawing, Slab sawing,
  GPR scan
- Hole Diameter, number
- Depth, number
- Number of Holes, number
- Core Material, text
- Seal Needed, checkbox
- Pipe Outside Diameter, number
- Wall Thickness, number
- Opening Width, number
- Opening Height, number
- Wall Material, text
- Cut Depth, number
- Linear Feet, number
- Scan Area, number

Measurements are in inches, except Linear Feet and Scan Area (square feet).
Leave the existing fields in Contractors and Jobs as they are. When you're done,
list the table's fields and their types so I can check them.
```

## Check the result

- **Job** links to Jobs and allows one job per service.
- **Service Type** has the four options, spelled the same as in the Fillout form.
- Softr also adds a **Job Services** field to Jobs. That's the other side of the link.
