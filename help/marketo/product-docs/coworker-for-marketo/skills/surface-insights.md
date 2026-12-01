---
description: Learn how Surface Insights lets you ask Coworker plain-language questions about Marketo Engage reporting, analytics, asset usage, and deliverability health.
title: Surface insights
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
---
# Surface insights {#surface-insights}

Surface Insights lets you ask questions about your Marketo Engage data in everyday language through Coworker. Use it to explore reporting and analytics, investigate asset and campaign usage, and summarize results without manually building a report or searching through Marketo.

>[!NOTE]
>
>Surface Insights is read-only: it analyzes and summarizes data but does not change leads, programs, campaigns, or assets. Results are limited to the workspaces you can access, and reporting data refreshes daily.

## Before you begin {#before-you-begin}

Make sure that:

- Surface Insights is enabled for your Marketo Engage subscription.
- You are signed in to the Marketo Engage subscription you want to query. Coworker must be able to verify your session.
- You have access to the workspaces whose data you want to analyze.

Availability and enabled capabilities can vary by subscription. If Surface Insights or a specific capability is unavailable, contact your Marketo admin or Adobe Support.

## How to access {#how-to-access}

1. In **My Marketo**, select the **CX Enterprise Coworker for Marketo Engage** tile.

1. In the Coworker chat panel, ask your question in plain language. Include a time period when it matters (e.g., "last 90 days," or "Q1 2026").

1. To invoke Surface Insights explicitly, enter `/surface-insights`.

1. Review the response, which may include a table or chart. Ask a follow-up question to narrow or extend the analysis (e.g., "Now show only webinar programs," or "Break that down by month").

## What you can ask {#what-you-can-ask}

Surface Insights includes several types of questions. The capabilities available to you depend on your subscription.

### Reporting and analytics {#reporting-and-analytics}

Ask about email performance and deliverability, programs, channels, revenue, and your lead database. For example:

- "Top 10 emails by click-to-open rate in the last 90 days."
- "Compare success rates across channels this year."
- "Show cost per success for webinar programs."
- "Which programs influenced the most pipeline?"
- "Summarize my lead database: marketable vs. opted-out vs. invalid."
- "Monthly new leads over the last 12 months."

### Asset and campaign search {#asset-and-campaign-search}

Search for where smart campaigns, fields, emails, landing pages, forms, and snippets are used, or ask about their contents. This capability is enabled separately for each subscription. If asset questions do not work, ask your Marketo admin or Adobe Support whether Asset & Campaign Search is enabled.

Example questions:

- "Which smart campaigns trigger on Fills Out Form 'Contact Us'?"
- "Which campaigns change Lead Status in their flow?"
- "Where is the field Lead Score used?"
- "What emails did we create this week?"
- "Which landing pages still mention an old domain?"

### Custom questions {#custom-questions}

If a prepared report does not fit your question, Coworker can build an analysis from your data. Each analysis is checked before it runs, and results come from read-only, validated queries.

For example: "What percentage of leads from paid webinars in Q1 reached MQL within 90 days?"

### Deliverability health checks {#deliverability-health-checks}

Ask for a deliverability health check to receive a verdict on recent sending health. The documented thresholds are:

| Metric | Verdict threshold |
| --- | --- |
| Hard bounce rate | **Fail** at 2% or higher |
| Spam complaint rate | **Fail** at 0.1% or higher |
| Unsubscribe rate | **Warning** at 0.5% or higher |
| Delivery rate | **Warning** below 95% |

For example, ask: "Run a deliverability health check for the last 30 days."

## Get more useful answers {#get-more-useful-answers}

- **Specify a time period.** "Last 30 days" or "Q1 2026" is clearer than "recently."
- **Name the item you mean.** Include the email, program, channel, or campaign name when you know it.
- **Ask for a count when results may be extensive.** For example: "How many active trigger campaigns use Person is Created?"
- **Use names from the Marketo interface.** Coworker understands both "Person" and "Lead" in campaign and field names.
- **Check data freshness.** Data refreshes daily, so activity from today may not appear yet.
- **Narrow questions to your workspace access.** If you cannot access every active workspace, ask about a workspace you can access rather than requesting an all-workspace report.

## Data access and limitations {#data-access-and-limitations}

### Workspace access {#workspace-access}

Results include only data from workspaces you can access. Some reports cover all workspaces and are available only to users who can access every active workspace. If you do not have access to all workspaces, ask a narrower question that names a workspace you can access, or ask an administrator to run the report.

### Data freshness and dates {#data-freshness-and-dates}

- Results reflect the most recent daily refresh; activity from today may not appear yet.
- Created-date filters are reliable. Updated-date filters may be inaccurate for some asset types, including landing pages and snippets. For questions such as "created this week," use a created-date filter.
- Campaign searches do not filter by recent changes. Ask for campaigns created after a specified date instead.

### Asset content search {#asset-content-search}

Text search inside assets covers landing page content. It does not search email bodies or subjects, and it does not find personalization tokens. To find token usage, ask which assets use a specific token.

If Coworker says asset data is not available yet, the asset data for your subscription may still be loading. Try again later or contact Adobe Support.

## Troubleshooting {#troubleshooting}

| What you see | What to do |
| --- | --- |
| Coworker says reporting tools are disabled in this environment. | Surface Insights may not be enabled for your subscription. Contact your Marketo admin or Adobe Support. |
| Coworker cannot verify your access to the subscription. | Sign out of Marketo Engage, sign back in, and try again. If the issue continues, contact Adobe Support. |
| "You don't have access to workspace 'X'." | Ask about a workspace you can access, or ask your administrator for access. |
| "This report isn't available with workspace-scoped access yet." | The report covers all workspaces and requires access to every active workspace. Ask a narrower question or ask an administrator to run it. |
| "The requested data is not available" or "Access to the requested data is restricted." | The data may not be available for your subscription. Try a different time range or contact Adobe Support. |
| "Reporting data is temporarily unavailable." | Try again in a few minutes. |
| Asset questions return "Asset search is not enabled for this subscription." | Ask your administrator or Adobe Support to enable Asset & Campaign Search. |
| Different results than what you expect. | Check the date range and workspace, confirm the data has refreshed, and compare against the same report in Marketo Engage. If the difference persists, contact Adobe Support with your question and the approximate time. |

## Example questions {#example-questions}

Use these prompts as a starting point. Replace dates and names with values relevant to your Marketo Engage subscription.

### Email performance and deliverability {#email-performance-and-deliverability}

- "Show me our email health for the last 90 days."
- "Top 10 emails by click-to-open rate in the last 90 days."
- "Run a deliverability health check for the last 30 days."
- "Show bounce and complaint rates by recipient domain."
- "How many leads haven't engaged in 180 days?"

### Programs, channels, and revenue {#programs-channels-and-revenue}

- "Which programs acquired the most leads in the last year?"
- "Compare success rates across channels this year."
- "Show cost per success for webinar programs."
- "Which programs influenced the most pipeline?"

### Lead database {#lead-database}

- "Summarize my lead database: marketable vs. opted-out vs. invalid."
- "Where are my leads coming from?"
- "Which sources have the worst invalid-email rates?"
- "Monthly new leads over the last 12 months."

### Campaign, field, and asset governance {#campaign-field-and-asset-governance}

- "Which smart campaigns trigger on Fills Out Form 'Contact Us'?"
- "Which campaigns change Lead Status in their flow?"
- "Where is the field Lead Score used?"
- "What emails did we create this week?"
- "Which landing pages still mention an old domain?"
