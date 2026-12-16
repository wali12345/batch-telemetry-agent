# Batch Telemetry Agent for Dynamics 365 finance and operations

A Copilot Studio agent that answers questions about Dynamics 365 finance and operations (F&O) **batch jobs** from the
telemetry your environment sends to **Application Insights**, in Microsoft Teams or Microsoft 365 Copilot.
An optional flow emails a batch performance digest every 4 hours.

It is a refined version of Microsoft's FastTrack
[Batch Framework Telemetry Agent](https://github.com/microsoft/Dynamics-365-FastTrack-Implementation-Assets/tree/master/Agents/AI%20ERP%20Agents/Batch-Framework-Telemetry-Agent)
(solution 1.0.0.3, MIT licence). Version 2.0.0.0 fixes the problems found in a review of that solution. The most
important are a deprecated, API-key based connector, a Microsoft email address as the default recipient, an
environment filter that did nothing, and KQL injection. See [CHANGES.md](CHANGES.md) for the full list.

> **Status.** The solution is checked offline: every topic validates against Microsoft's Copilot Studio YAML
> schema, cross-references are consistent, and every query the agent can build passes a KQL syntax and schema check.
> It has **not yet been imported into a tenant**, so import it into a development environment first and work through
> [docs/test-checklist.md](docs/test-checklist.md) before you roll it out.

---

## What you can ask

| Topic | Example question | Default window |
|---|---|---|
| Batch job errors | "Show batch job errors in the last hour" | 1 hour |
| Batch task failures | "Which batch tasks failed today?" | 1 hour |
| Batch execution history | "How long did batch jobs take in the last 24 hours?" | 1 hour |
| Execution history for a batch job | "Show the tasks of batch job 5637144576 for the last 7 days" | 24 hours |
| Expected duration of a batch job | "How long will batch job 5637144576 take?" | 7 days of history |
| Batch performance analysis | "Analyse batch performance for the last 4 hours" | 4 hours |
| Batch throttling | "Was batch processing throttled this morning?" | 1 hour |
| Batch thread availability | "How many batch threads are free right now?" | 1 hour |
| Batch tasks per AOS | "How is batch load spread across AOS instances?" | 1 hour |
| Batch priority distribution | "Show batch tasks by priority" | 1 hour |
| Errors by legal entity | "Which company had the most errors this week?" | 1 hour |
| Batch telemetry health check | "Is batch telemetry arriving?" | 24 hours |
| Change time range | "Use the last 24 hours", "use yesterday", "use a custom time range" | — |
| Filter by environment | "Use environment 6f1c…", "show all environments again" | all environments |

Time windows can be minutes, hours or days (`30m`, `6h`, `7d`, "last 2 days", up to 90 days), `today`,
`yesterday`, or a custom UTC range (`2026-12-01 08:00 to 2026-12-01 10:30`). A window the user chooses is kept for
the rest of the conversation, and every answer says which window and environment it used. All times are UTC.

## How it works

```mermaid
flowchart LR
    U["User in Teams or<br/>Microsoft 365 Copilot"] --> A["Copilot Studio agent<br/>(generative orchestration)"]
    A --> T["Topic<br/>e.g. Batch job errors"]
    T --> H["Set time range helper<br/>+ environment filter"]
    T -->|KQL built from a fixed template| F["Agent flow<br/>Batch telemetry - Run query"]
    F -->|"Azure Monitor Logs connector<br/>(user's own Entra ID)"| AI[("Application Insights<br/>D365 telemetry")]
    F -->|"rows as CSV, row count, error"| T
    T --> G["Generative answer<br/>grounded only on those rows"]
    G --> U
    R["Every 4 hours<br/>(turned off by default)"] --> D["Agent flow<br/>Performance digest"]
    D --> AI
    D --> P["AI Builder prompt"] --> M["Outlook email<br/>+ CSV attachment"]
```

1. The agent's orchestrator picks a topic from the question and passes any time window the user mentioned.
2. The topic resolves the time window and environment filter, then builds its KQL from a fixed template. Only
   values the agent has checked (time spans, UTC dates, digits-only job IDs, environment IDs) are inserted.
3. The topic calls one agent flow, which runs the query with the **Azure Monitor Logs** connector against the
   Application Insights resource named in environment variables, and returns the rows as CSV.
4. The topic summarises the rows with a generative answer that may use only those rows, or says plainly that
   nothing was found or that the query failed.

[docs/how-it-works.md](docs/how-it-works.md) explains every topic, query, flow and design decision in detail.

## What's in the solution

| Component | Name | Notes |
|---|---|---|
| Agent | Batch Telemetry Agent | Teams and Microsoft 365 Copilot channels, Entra ID sign-in |
| Topics | 16 batch topics + system topics | "Run a custom telemetry query" ships turned off |
| Agent flow | Batch telemetry - Run query | Called by every topic; uses the user's own connection |
| Agent flow | Batch telemetry - Performance digest (every 4 hours) | Ships turned off; uses the flow owner's connections |
| AI Builder prompt | Batch performance digest prompt | Used only by the digest flow |
| Connection references | Azure Monitor Logs, Dataverse, Office 365 Outlook | |
| Environment variables | Subscription ID, resource group, Application Insights name, digest environment ID, digest recipients | The first three are required |

## Prerequisites

- **Telemetry.** Your F&O environment sends telemetry to an Application Insights resource (Monitoring and
  telemetry parameters in F&O), and batch events (`BatchTaskStart`, `BatchTaskFinished`, `BatchTaskFailure`,
  `BatchThrottled`, `BatchThreadInfo`) are arriving. Run [queries/TelemetryHealthCheck.kql](queries/TelemetryHealthCheck.kql)
  in Application Insights > Logs to check.
- **Power Platform.** An environment with Dataverse and Copilot Studio, and permission to import solutions.
  Agent flows run under your Copilot Studio capacity; check with your licensing admin that the premium Azure
  Monitor Logs connector is covered for your plan. Generative answers and the digest's AI Builder prompt use
  Copilot Studio or AI Builder credits.
- **Azure access.** Every person who uses the agent needs read access to the Application Insights resource
  (for example the **Monitoring Reader** or **Reader** role, best granted to a security group), because the query
  flow runs with each user's own sign-in. See [Security](#security) for the alternative.
- **Digest (optional).** A mailbox for the person whose Office 365 Outlook connection the digest uses. Mail is sent
  from that mailbox.

## Set it up

1. **Get the solution zip.** Use the `BatchTelemetryAgent_2_0_0_0.zip` from a release or the CI build, or build it
   yourself (see [Develop](#develop)).
2. **Use a clean environment.** Import into a development environment first. If Microsoft's 1.0.0.3 is installed in
   the environment, delete it before you import: an unmanaged upgrade does not remove components that were
   deleted (the old Test topic, the four KQL-rewriting prompts, the API-key connection references).
3. **Import.** In [Power Apps](https://make.powerapps.com) go to **Solutions > Import solution**, pick the zip and,
   when asked:
   - create or pick connections for **Azure Monitor Logs** (sign in with your Entra ID account), **Microsoft
     Dataverse** and **Office 365 Outlook**;
   - enter the environment variables: the Azure **subscription ID**, the **resource group** and the
     **Application Insights name** of the resource that holds the F&O telemetry. Leave the digest environment ID
     and the digest recipients empty for now.
4. **Test in Copilot Studio.** Open the **Batch Telemetry Agent**, open the test pane and ask
   "Is batch telemetry arriving?". The first time, you're asked to allow the Azure Monitor Logs connection. Work
   through [docs/test-checklist.md](docs/test-checklist.md).
5. **Give users access.** Assign Monitoring Reader (or Reader) on the Application Insights resource to the security
   group of people who will use the agent. Share the agent with the same group in Copilot Studio.
6. **Publish.** Publish the agent, then turn on the **Teams and Microsoft 365 Copilot** channel and make it available
   to the group.
7. **Turn on the digest (optional).** Set **Batch digest recipients** to one or more semicolon-separated addresses
   (and **Batch telemetry - Digest environment ID** if several environments share the resource), then turn on the
   flow **Batch telemetry - Performance digest (every 4 hours)**.

## Use it

- Ask in plain language; see the table above. Unless you say otherwise, answers cover the last hour (4 hours for
  the performance analysis, 24 hours for one batch job).
- "Use the last 24 hours" changes the window for the rest of the conversation; "reset the time range" returns to
  the defaults; "what time range are you using?" shows it. "Start over" clears both the window and the environment
  filter.
- If several F&O environments send telemetry to the same resource, ask for a health check to see their IDs, then
  say "use environment <ID>". "All environments" removes the filter.
- Answers are AI-generated summaries of real telemetry rows. Each one states its window and row limits; check
  anything you act on in Application Insights with the matching file in `queries/`.

## Security

- **No secrets.** The agent signs in to Azure Monitor Logs with Entra ID. There are no API keys to store or rotate.
- **User's own permissions.** The query flow uses each user's own connection, so people only see the telemetry
  their Azure role allows. If you'd rather not give every user Azure access, change the flow's Azure Monitor Logs
  connection to a fixed one (for example a service principal connection) in the flow's run-only user settings.
  Then anyone who can chat with the agent can read batch telemetry through its built-in topics; keep the custom
  query topic turned off in that case.
- **Fixed queries.** Topics only send queries built from templates in the solution, with checked values. The agent
  instructions forbid writing KQL. The custom query topic, which runs KQL a user types, is turned off.
- **Data in prompts.** Query rows (job names, error messages, legal entities) are passed to the generative answer
  and, for the digest, to the AI Builder prompt. Node-level details are not stored in conversation transcripts.
- **Digest email.** The digest sends only to the addresses in the recipients variable, from the flow owner's
  mailbox, and only when there was batch activity.

## Develop

The solution lives unpacked in `src/` (the contents of the solution zip). Requirements: Python 3.10+ and, for the
KQL check, Node.js 18+.

```bash
pip install -r requirements.txt
(cd tools/kql-check && npm ci)

python scripts/validate.py          # schema, references, hygiene and KQL checks
python scripts/export_queries.py    # refresh queries/*.kql from the topics
python scripts/build_solution.py    # validate, then write dist/BatchTelemetryAgent_<version>.zip
```

To bring changes made in Copilot Studio back into the repository, export the solution (unmanaged) from Power Apps,
unzip it over `src/` (delete the old contents first so removed components disappear), then run the validator and
the query export and commit. The GitHub Actions workflow in `.github/workflows/validate.yml` runs the same checks on
every push and uploads the built zip as an artifact.

| Path | Contents |
|---|---|
| `src/` | The unpacked solution: agent, topics (`botcomponents/*/data`), flows (`Workflows/`), AI prompt and connection references (`customizations.xml`), environment variables |
| `queries/` | Every query the agent runs, rendered with defaults, to paste into Application Insights > Logs |
| `scripts/` | Validator, query export and solution build |
| `tools/kql-check/` | Offline KQL parser and schema check (Microsoft's Kusto language service) |
| `tools/schema/` | Microsoft's published Copilot Studio YAML schema, used by the validator |
| `docs/` | How it works, and the test checklist for a first import |

## Troubleshooting

| Symptom | What to check |
|---|---|
| "I couldn't read the batch telemetry" with an authorization error | The user needs Monitoring Reader or Reader on the Application Insights resource. If the resource is workspace-based, the Log Analytics workspace must allow resource-context permissions ("Use resource or workspace permissions"). |
| "...could not be found" or similar | Check the three environment variables (subscription ID, resource group, Application Insights name), then turn the query flow off and on so it picks up new values. |
| Every answer says nothing was found | Ask "Is batch telemetry arriving?". If batch events are missing, check the F&O telemetry setup. If an environment filter is set, say "all environments". |
| The agent times out on long windows | Copilot Studio waits at most 100 seconds for an agent flow. Narrow the window, or use the `.kql` file in the portal for long ranges. |
| `FlowMakerConnectionBlocked` | You switched the query flow to a fixed connection and your environment blocks maker credentials; allow it or go back to user connections. |
| Thread or throttling topics never return data | `BatchThreadInfo` and `BatchThrottled` may not be switched on for your environment, or there was simply no throttling. The health check shows which events arrive. |
| The digest never arrives | The flow ships turned off; turn it on. It only emails when the recipients variable is set and batch tasks ran in the last 4 hours. Check the flow's run history. |

## Licence

MIT. The original solution is Copyright (c) Microsoft Corporation and published under the MIT licence; the changes
in this repository are published under the same licence. See [LICENSE](LICENSE). `tools/schema/` contains Microsoft's
Copilot Studio schema under its own MIT licence. This project is not supported by Microsoft.
