---
description: Learn how the Coworker observability skill answers plain-language questions about lists, people, emails, campaigns, and CRM sync activity in Marketo Engage.
title: Observability
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
---
# Observability {#observability}

Ask questions in plain language to understand activity in your Marketo instance, for example, what changed a person's field, why a campaign did or did not act, how someone joined a list, whether an email was delivered, or what is scheduled to run.

## About the observability skill {#about-the-observability-skill}

The observability skill is available from the Coworker chat rail on a Marketo page. It selects a matching skill recipe and runs that recipe once. The recipe reads Marketo data through `marketo-mcp` tools, handles paging and counting, and returns a compact result for the agent to explain.

Answers identify causes from the activity record, for example, a campaign, a source such as an import, API, CRM sync, or form, a Marketo user, or a recorded reason. The skill does not guess. Under **How it's answered**, each answer shows the skill step, command, and tool calls used.

### Important information {#important-information}

- **Read-only:** The skill reads and explains data; it does not change Marketo data.
- **Activity history:** Marketo retains activity for approximately 90 days. Older changes may not be visible; the answer notes this when the time window matters.
- **Time zone:** Times in answers are in UTC. The chat rail may display them in your local time zone.
- **Response time:** Most answers take a few seconds of tool time. List additions and removals by week may take about 20 seconds.

## What you can investigate {#what-you-can-investigate}

| Area | Questions you can ask | Example of the result |
| --- | --- | --- |
| **Lists (LST)** | Whether a static list exists; lists created during a period; list details and member count; who is on a list; additions and removals over time; and how people were added. | A member count, a weekly additions/removals table, or additions grouped by campaign, import, and API. |
| **People (PPL)** | Who or what changed a field; why a score changed; how a person was created or added to a list; unsubscribe and invalid-email status; whether a form fill was processed; and who deleted people. | The campaign and flow action that changed a field, with the time and source. |
| **Emails (EML)** | Whether an email was sent to a person, delivered, or bounced; why it bounced; and why it was sent more than once. | Delivery or bounce details and, when available, the recorded rejection reason. |
| **Campaigns (CMP)** | Why a campaign acted or skipped a person; which trigger fired; campaign rules and unmet criteria; the last flow step reached; how long the campaign took to act; what happens after a wait step; and scheduled runs. | Why a person matched a trigger but did not run again, such as a qualification rule. |
| **CRM sync (CRM)** | Whether the Salesforce integration is still creating people and when the latest person arrived. | Whether a person was created, when the latest one arrived, and results grouped by Lead Source. |
| **Imports, API, and integrations (INT)** | Webhook failures during a time window, including errors and related campaigns. | Failures grouped by error and campaign, or confirmation that none were found in the requested period. |

## How to use {#how-to-use}

1. In Marketo Engage, click the **Coworker** icon to access the Coworker chat rail.

   ![](assets/observability-1.png)

1. Ask a plain-language question. Include the exact person, campaign, list, or email name or ID when you can.

1. Review the answer and its **How it's answered** details to see the skill step, command, and tool calls.

1. Follow up if you need more detail. Answers may offer related information, such as a campaign's flow steps.

>[!TIP]
>
>Prompts marked **(Open the list first)** use the list open beside the chat. Open the relevant list before asking.

## Example prompts {#example-prompts}

Replace bracketed text with your own values. Use exact names, IDs, fields, and time windows where possible.

### Lists {#lists}

- Is there a static list called "[list name]"?
- Which static lists were created in [month]?
- Open list [list ID] in Marketo.
- Show me this list. **(Open the list first.)**
- How many people are in this list? **(Open the list first.)**
- Who is on this list? **(Open the list first.)**
- Who was added to or removed from this list since [date], by week? **(Open the list first.)**
- How did people get into this list: which campaigns, imports, or API calls added them? **(Open the list first.)**

### People {#people}

- Who changed [field] for [email address], and what was the source?
- Why did [email address]'s lead score go up by [number]?
- Which system last changed [field] for [email address]: a CRM sync, an import, a form, or the API?
- How was [email address] created: by a form, an import, the API, or a CRM sync?
- Why was [email address] added to the [list name] list?
- Is person [person ID] unsubscribed, or is the email address marked invalid?
- Was [email address]'s form fill processed? Which campaign did it trigger?
- Who deleted people in the last 90 days, and when?

### Emails {#emails}

- Was the email "[email name]" sent to person [person ID], and was it delivered or did it bounce?
- Why did person [person ID] get the "[email name]" email [number] times on [date]?
- Why did the "[email name]" email to person [person ID] bounce?

>[!TIP]
>
>If the email name uses Marketo's `Program.Email` format, the skill may need to retry using the email's own name or ID, or ask you to choose among matching emails. Providing the email ID up front can avoid this ambiguity.

### Campaigns {#campaigns}

- Why did "[campaign name]" act on [email address]? Which trigger fired?
- Why didn't "[campaign name]" act on [email address] when they [action] the second time?
- Why did [email A] qualify for "[campaign name]" but [email B] didn't?
- What are the rules for "[campaign name]", and which ones does [email address] not meet?
- Why did "[campaign name]" skip [email address] the second time? Was it the qualification rule or communication limits?
- Which step of "[campaign name]" did [email address] last reach, and when?
- How long after [email address] filled out the form did "[campaign name]" act on them?
- Is the next step for [email address] in "[campaign name]" a wait, and when should it end?
- Did every batch campaign scheduled for today run?
- Which campaigns are scheduled to run in the next 7 days?

### CRM sync, imports, and integrations {#crm-sync-imports-and-integrations}

- Is our Salesforce integration still creating new people? When did the last one arrive?
- Which webhooks failed in the last [number] hours, with what errors, and in which campaigns?

## Get better answers {#get-better-answers}

- **Name the person and campaign.** Use the person's email address or ID and the campaign's exact name. This helps the question work in a new chat from any page.
- **Specify the field or time window.** For example, ask about `Lead Status`, "since August 7," or "the last 90 days."
- **Ask for the cause.** Questions such as "why" and "which system" help identify the source recorded in the activity.
- **Follow up on offered details.** If the answer offers related information, such as campaign flow steps, ask for it.
- **Check "Changes after" notes.** Some answers change after a known date, such as when a wait step ends.
