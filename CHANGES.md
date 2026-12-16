# Changes from Microsoft's version 1.0.0.3

This repository starts from Microsoft's **Batch Framework Telemetry Agent**, solution
`BatchMonitoringAgent_Solution` 1.0.0.3, published in
[Dynamics-365-FastTrack-Implementation-Assets](https://github.com/microsoft/Dynamics-365-FastTrack-Implementation-Assets/tree/master/Agents/AI%20ERP%20Agents/Batch-Framework-Telemetry-Agent)
under the MIT licence. Version 2.0.0.0 keeps the solution's unique name, publisher and component names, so the
lineage stays clear, and fixes the issues below.

## Critical

| # | Problem in 1.0.0.3 | Fix in 2.0.0.0 |
|---|---|---|
| 1 | Every query used the **Azure Application Insights connector** with an App ID and API key. The connector is deprecated, and Microsoft is retiring API-key access to Application Insights (announced for 31 March 2027). Creating new API keys may already fail. | All queries go through the **Azure Monitor Logs** connector, which signs in with Microsoft Entra ID. No keys. |
| 2 | The 4-hour analysis flow's email environment variable defaulted to a **Microsoft employee's address**. Anyone who imported the solution without changing it sent batch data outside their tenant. | The recipients variable has no default, and the digest sends nothing while it is empty. The validator fails the build if any email address appears in `src/`. |
| 3 | Each user had to type the App ID and API key into a connection, so the secret was spread to every user. | Connections use Entra ID. Users see only the data their Azure role allows. |
| 4 | The "date range and environment" topic declared `_environment` but **never filtered on it**, so the environment filter silently did nothing. | A shared environment filter (`use environment <ID>`) is added to every query, and the health check lists the IDs that send data. |
| 5 | The batch job ID was pasted straight into KQL (`let _batchJobId = "<user text>"`), which allowed **KQL injection**. | Job IDs must be digits only (checked with `IsMatch`). Time windows and environment IDs are also checked before they reach a query. |

## Major

| # | Problem in 1.0.0.3 | Fix in 2.0.0.0 |
|---|---|---|
| 6 | Four AI Builder prompts ("Modify KQL...") asked a language model to **rewrite the KQL** for each date range. Results were non-deterministic, cost AI credits on every question, and contained instructions about `{TimeRange}` that did not apply. | Queries are built deterministically in Power Fx from fixed templates. The four prompts were removed. |
| 7 | The prediction topic left the placeholder `datetime(YourEndTime)` in its query. A second copy of the query (`Topic.Kql`, a different variable from `Topic.KQL`) was a single line starting with `//`, so the whole query was a comment. | The duration estimate is a fixed query: median, 75th and 95th percentile of past completed tasks (7 days by default, or the history the user asks for), adjusted for current throttling, free threads and queue length. |
| 8 | "Execution history for a batch job ID" only looked at the **last 15 minutes**, although its description said the last hour and its connector call said 7 days. | Defaults to 24 hours and accepts any window up to 90 days. |
| 9 | That topic sent an HTML table to a code-interpreter prompt whose Python code read **tab-separated** data, so parsing failed. | The flow returns CSV and the topic summarises it with a generative answer grounded only on those rows. |
| 10 | The "jobs running during throttling" query filtered single events (`isempty(EndTime) and isnotempty(StartTime)`), so it listed every task that started, not those running while throttled. | Tasks are rebuilt from start, finish and failure events and joined to the 5-minute periods in which throttling happened. |
| 11 | Time windows were inconsistent or mislabelled: "Batch exceptions past 1 day" looked at 1 hour, the greeting promised 15 minutes, errors by legal entity used 30 days. | One shared, visible time window (last hour by default) that the user can change. Every answer states the window it used. |
| 12 | The "4 hour batch jobs analysis" flow was **not scheduled**: it ran whenever someone asked in chat, and emailed the list every time. | The digest flow runs on a 4-hour recurrence, ships **turned off**, and only emails when there is activity and recipients are set. It attaches the data as CSV. |
| 13 | Raw query results were dumped into chat. | Each topic summarises its rows with a grounded generative answer and shows row caps. |
| 14 | The agent instructions contradicted each other ("DO NOT call Test" and "Always use Test"), forced Code Interpreter on every answer and referred to a Microsoft Learn MCP server that was not in the solution. | Instructions rewritten: scope, topic routing, time window and environment handling, and an output rule that stops the agent repeating or embellishing topic answers. |
| 15 | Charts used the deprecated `VisualizeQuery` operation and were sent to chat as text. | Charts were removed; use the queries in `queries/` with the chart view in Application Insights. |

## Housekeeping

- Connection references: 7 → 3 (Azure Monitor Logs, Dataverse for the AI Builder prompt, Office 365 Outlook for the digest).
- Removed about 470 KB of real batch telemetry that was embedded as test data in the "Sample Prompt" AI model.
- Removed an orphaned AI plugin and custom API that pointed at an AI model missing from the solution, and the `MissingDependency` it caused.
- Removed the unused `environmentId` global variable component and Microsoft's bot registration details from `bot.xml`.
- Renamed topics with unclear names (`Test`, `Untitled`) by replacing them; display names now say what each topic does.
- Model hint no longer uses the preview model channel. Node-level details are no longer stored in conversation transcripts.
- Added the Microsoft 365 Copilot channel next to Teams.
- New topics: Change time range, Filter by environment, Batch telemetry health check, and a turned-off "Run a custom telemetry query" for administrators.
- New tooling: offline validator (Copilot Studio schema, references, KQL syntax and schema), query export, solution build and a GitHub Actions workflow.
