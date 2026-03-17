# Lab 2 — Build with the Power BI Modeling MCP Server

This lab moves from quick wins into a deeper modeling workflow with the Power BI Modeling MCP server. Participants inspect a live semantic model, apply real modeling changes through tools, and finish with a smaller offline PBIP-folder exercise.

## What you will do

- Verify that the Power BI Modeling MCP server is available in VS Code
- Connect Copilot to a live Power BI Desktop model
- Inspect model structure through MCP tools
- Apply modeling changes through MCP instead of editing TMDL manually
- Connect to a local PBIP semantic-model folder at the end

## Before You Start

You need:

- Power BI Desktop
- Visual Studio Code
- GitHub Copilot Chat
- Power BI Modeling MCP extension
- The shared sample model:
  - `Sales.pbix`

## Exercise 1 — Verify the MCP Server

1. Open a new VS Code window, no folder opened.
2. In VS Code, open the Command Palette.
3. Run `MCP: List Servers`.
4. Confirm that `powerbi-modeling-mcp` is listed.

![copilot-list-servers](resources/img/copilot-list-servers.png)

![copilot-mcp-server](resources/img/copilot-mcp-server.png)

5. Start or restart the server.

![copilot-mcp-server-start](resources/img/copilot-mcp-server-start.png)

6. Open Copilot Chat, start a new session, and confirm the MCP tools are available.

![copilot-mcp-server-tools](resources/img/copilot-mcp-server-tools.png)

## Exercise 2 — Connect to a Live Desktop Model

1. Open `Sales.pbix` in Power BI Desktop.
2. Arrange Power BI Desktop and VS Code side by side.
3. In Copilot Chat, prompt:

```text
Connect to the 'Sales' Power BI Desktop local instance.
Use the Power BI Modeling MCP tools.
```

4. *If the agent tries to work against PBIP/TMDL files instead of the live Desktop instance, be explicit:*

```text
Connect to the 'Sales' Power BI Desktop local instance.
Do not use TMDL or PBIP files.
Use only MCP tools.
```

![copilot-mcp-server-connect](resources/img/copilot-mcp-server-connect.png)

## Exercise 3 — Inspect the Model Through MCP

Goal: Get comfortable with the inspection pattern before you start changing anything.

Run a few discovery prompts such as:

```text
What are the largest tables in my semantic model?
```

```text
Summarize the model in plain English: fact tables, dimensions, key measures, and obvious modeling risks.
```

```text
List the measures that appear to be time-intelligence measures.
```

![copilot-mcp-server-largest-tables](resources/img/copilot-mcp-server-largest-tables.png)

## Exercise 4 — Apply Real Modeling Changes Through MCP

Goal: Make the transition from read-only inspection to agent-driven edits.

1. Prompt:

```text
Set descriptions on all measures in my model.
Use business-friendly language and incorporate this business context:

- sells products from a series of brands across multiple countries
- operates physical retail stores and an online platform
- offers clothing, home goods, and electronics
- serves customers in both digital and in-store experiences
```

2. Observe the MCP tool calls and approve the server for the session if you are prompted repeatedly.

![copilot-mcp-server-apply-descriptions](resources/img/copilot-mcp-server-apply-descriptions.png)

![copilot-mcp-server-approval](resources/img/copilot-mcp-server-approval.png)

3. Verify the results in Power BI Desktop.

![copilot-mcp-server-measure-descriptions](resources/img/copilot-mcp-server-measure-descriptions.png)

## Exercise 5 — More Complex MCP Changes

Choose at least two of the following:

- Create a French translation culture for the model, including tables, columns, and measures.
- Move all measures into a `_MEASURES_` table.
- Review one expensive measure and produce an optimized version side by side.
- Create an `About` table that documents author, version, and model description.

Suggested prompts:

```text
Create a French translation culture for this model using MCP tools only.
```

```text
Move all measures into a dedicated '_MEASURES_' table.
Preserve display folders and do not break measure references.
```

```text
Create an About table for this model with fields for Developed by, Version, Description, and Last Refresh.
Use MCP tools only.
```

For the performance exercise, ask the agent to keep the original measure and prove equivalence before replacing anything.

## Exercise 6 — Connect to a Local PBIP Folder

Goal: Learn that the MCP workflow is not limited to a live Desktop session.

1. If you do not already have a PBIP project, save `Sales.pbix` as PBIP now and open the PBIP project folder in VS Code.
2. Locate the semantic-model definition folder:

```text
<Your PBIP Folder>\<ProjectName>.SemanticModel\definition
```

3. Start a new chat session.
4. Prompt:

```text
Connect to the semantic model in this local PBIP definition folder:
<paste full path here>

Use the Power BI Modeling MCP tools and treat this as an offline PBIP model.
```

5. Apply one small change, for example:

- add descriptions to one table
- create an `About` table
- review naming consistency and suggest fixes

This is intentionally smaller than the live Desktop work. The point is to show the second connection mode and how it fits into a source-controlled workflow.

## Debrief

By the end of this lab, participants should understand that the MCP server is useful for:

- discovering model structure quickly
- making targeted semantic-model changes through tools
- shifting between live Desktop work and local PBIP-folder work

## Further Ideas for Exploration

- With the Modeling MCP server enabled, ask the agent about its skills with respect to semantic models
- Note that the MCP server is also able to connect to a semantic model in a Fabric workspace. Try this on your own. Note, however, that it is stongly recommended to perform such agentic modeling changes only to non-production models/workspaces.
