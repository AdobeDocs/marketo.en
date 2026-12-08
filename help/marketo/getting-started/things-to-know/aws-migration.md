---
description: Learn how the AWS migration affects your Marketo Engage subscription, including the schedule, expected service impacts, and recommended preparation steps.
title: AWS Migration
feature: Getting Started
exl-id: a4bb6c23-ec63-43ec-9fbe-b1cb3928f233
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
---
# AWS Migration {#aws-migration}

Over the next several months, all Marketo Engage subscriptions are being migrated from a private data center to the AWS public cloud to improve reliability, scalability, and speed.

You will receive an email as well as an in-app notification approximately 30 days prior to [your migration](#identify). Use this guide to prepare.

## Recommended actions {#actions}

During your migration window, all Marketo Engage services will be unavailable. We recommend taking the following steps to mitigate any impact on your business.

* **Avoid creating or updating leads/people** or running processes that modify Person records.

* **Do not trigger follow-on processes**, as all scheduled campaigns will be paused.

* **Temporarily disable any integrations** that send or receive data to or from Marketo Engage.

* **Avoid running** data imports or exports, or any major lead/person-generation campaigns.

* **Review and update IP allowlists** for login, API access, email sending, web tracking, and integrations (such as CRM sync and Webhooks).

* **Add new IP addresses** and keep your current IPs as-is. See the [table below](#ip-addresses) for the IP addresses to add.

## Expected service impacts {#impacts}

The impacts below require no action on your part.

* **CRM integrations and LaunchPoint services** will be disabled but should resume automatically afterward.
* **Landing pages, forms, and data collection** will be unavailable, and a maintenance message will be displayed (see below).

   ![Message your customers see when they access your Marketo Engage Landing Pages during the downtime](assets/maintenance-in-progress.png)

>[!IMPORTANT]
>
>If you use [external forms](/help/marketo/product-docs/demand-generation/forms/form-actions/embed-a-form-on-your-website.md){target="_blank"} and want to avoid losing form submission data collected while Marketo Engage is unavailable during your migration window, contact [Adobe Support](https://experienceleague.adobe.com/en/support){target="_blank"} **at least two business days** beforehand and provide the Form ID and your subscription's Munchkin ID.

## Identify your data center/pod {#identify}

Before reviewing the schedule below, [learn how to identify](/help/marketo/getting-started/things-to-know/system-status-notifications.md#identify){target="_blank"} what data center and pod/server your subscription is located in.

## Schedule {#schedule}

New dates and data center/pod information are periodically added or changed, so monitor this schedule for updates. There is no option to opt out or request your migration be moved to a different date. 

If for some reason a migration is unsuccessful, you will be notified and Adobe will reschedule it.

+++2026 schedule

### July 2026 {#july-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Time</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>July 8, 2026</td>
   <td>AB69<br>
   AB64</td>
   <td>5 p.m. PDT<br>
   6 p.m. PDT</td>
   <td>Completed<br>
   Completed</td>
  </tr>
  <tr>
   <td>July 9, 2026</td>
   <td>AB70</td>
   <td>5 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>July 11, 2026</td>
   <td>AB46</td>
   <td>10 a.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>July 13, 2026</td>
   <td>NLD101</td>
   <td>10 a.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>July 15, 2026</td>
   <td>NLD102<br>
   NLD104</td>
   <td>10 a.m. PDT<br>
   11 a.m. PDT</td>
   <td>Completed<br>
   Completed</td>
  </tr>
  <tr>
   <td>July 17, 2026</td>
   <td>NLD103<br>
   NLD105</td>
   <td>10 a.m. PDT<br>
   11 a.m. PDT</td>
   <td>Completed<br>
   Completed</td>
  </tr>
  <tr>
   <td>July 21, 2026</td>
   <td>AB54</td>
   <td>5 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>July 23, 2026</td>
   <td>AB48</td>
   <td>5 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>July 31, 2026</td>
   <td>AB43</td>
   <td>3 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  </tbody>
</table>

### August 2026 {#aug-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Time</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>August 12, 2026</td>
   <td>AB61<br>
   AB17</td>
   <td>3 p.m. PDT<br>
   4 p.m. PDT</td>
   <td>Completed<br>
   Completed</td>
  </tr>
  <tr>
  <td>August 13, 2026</td>
   <td>AB68</td>
   <td>4 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>August 20, 2026</td>
   <td>AB42</td>
   <td>5 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>August 26, 2026</td>
   <td><i>AB40</i><br>
   AB50</td>
   <td><i>5 p.m. PDT</i><br>
   6 p.m. PDT</td>
   <td><i>Postponed (date TBD)</i><br>
   Completed</td>
  </tr>
  <tr>
   <td>August 28, 2026</td>
   <td><i>AB53</i><br>
   AB56</td>
   <td><i>3 p.m. PDT</i><br>
   4 p.m. PDT</td>
   <td><i>Postponed (date TBD)</i><br>
   Completed</td>
  </tr>
  </tbody>
</table>

### September 2026 {#sep-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Time</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>September 8, 2026</td>
   <td>AB01<br>
   AB02</td>
   <td>5 p.m. PDT<br>
   6 p.m. PDT</td>
   <td>Completed<br>
   Completed</td>
  </tr>
  <tr>
   <td>September 10, 2026</td>
   <td>AB03</td>
   <td>5 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>September 15, 2026</td>
   <td>AB05</td>
   <td>5 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>September 17, 2026</td>
   <td>AB07</td>
   <td>5 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>September 22, 2026</td>
   <td>AB09</td>
   <td>5 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>September 25, 2026</td>
   <td><i>AB10</i><br>
   AB11</td>
   <td><i>4 p.m. PDT</i><br>
   5 p.m. PDT</td>
   <td><i>Postponed (date TBD)</i><br>
   Completed</td>
  </tr>
  <tr>
   <td>September 29, 2026</td>
   <td><i>AB14</i></td>
   <td><i>6 p.m. PDT</i></td>
   <td><i>Postponed (date TBD)</i></td>
  </tr>
  </tbody>
</table>

### October 2026 {#oct-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Time</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>October 1, 2026</td>
   <td>AB16</td>
   <td>6 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>October 9, 2026</td>
   <td>AB19<br>
   AB22</td>
   <td>4 p.m. PDT<br>
   5 p.m. PDT</td>
   <td>Completed<br>
   Completed</td>
  </tr>
  <tr>
   <td>October 16, 2026</td>
   <td>AB23</td>
   <td>4 p.m. PDT</td>
   <td>Completed</td>
  </tr>
   <tr>
   <td>October 21, 2026</td>
   <td>AB38</td>
   <td>5 p.m. PDT</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>October 22, 2026</td>
   <td>AB51<br>
   AB52</td>
   <td>5 p.m. PDT<br>
   6 p.m. PDT</td>
   <td>Completed<br>
   Completed</td>
  </tr>
  <tr>
   <td>October 28, 2026</td>
   <td>AB15<br>
   AB25</td>
   <td>5 p.m. PDT<br>
   6 p.m. PDT</td>
   <td>Completed<br>
   Completed</td>
  </tr>
  </tbody>
</table>

### November 2026 {#nov-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Time</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>November 6, 2026</td>
   <td>AB18</td>
   <td>4 p.m. PST</td>
   <td>Completed</td>
  </tr>
  <tr>
   <td>November 18, 2026</td>
   <td><i>SJ14</i></td>
   <td><i>5 p.m. PST</i></td>
   <td><i>Postponed (date TBD)</i></td>
  </tr>
  <tr>
   <td>November 20, 2026</td>
   <td>AB44<br>
   SJ38</td>
   <td>5 p.m. PST<br>
   6 p.m. PST</td>
   <td>Completed<br>
   Completed</td>
  </tr>
  </tbody>
</table>

+++

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Time</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>January 14, 2027</td>
   <td>SJ01<br>
   ABQ</td>
   <td>4 p.m. PST<br>
   5 p.m. PST</td>
   <td>On schedule<br>
   On schedule</td>
  </tr>
  <tr>
   <td>January 20, 2027</td>
   <td>AB04<br>
   SJ19</td>
   <td>4 p.m. PST<br>
   5 p.m. PST</td>
   <td>On schedule<br>
   On schedule</td>
  </tr>
  <tr>
   <td>January 22, 2027</td>
   <td>SJ27<br>
   AB21</td>
   <td>4 p.m. PST<br>
   5 p.m. PST</td>
   <td>On schedule<br>
   On schedule</td>
  </tr>
  <tr>
   <td>January 27, 2027</td>
   <td>SJ03<br>
   AB12</td>
   <td>4 p.m. PST<br>
   5 p.m. PST</td>
   <td>On schedule<br>
   On schedule</td>
  </tr>
  <tr>
   <td>January 29, 2027</td>
   <td>SJ39<br>
   SJ29</td>
   <td>4 p.m. PST<br>
   5 p.m. PST</td>
   <td>On schedule<br>
   On schedule</td>
  </tr>
  </tbody>
</table>

## IP addresses to add {#ip-addresses}

If your organization uses an IP allowlist, firewall, access control list, security group, or any other server or third-party service configured to accept connections from Marketo Engage, work with your IT department to add the IP addresses listed in the table below for your data center.

<table>
<tbody>
<tr>
  <th style="width:25%">Data Center</th>
  <th style="width:75%">IP Addresses</th>
</tr>
<tr>
  <td>AB</td>
  <td>54.160.246.246<br>
  54.237.141.197<br>
  52.20.211.99</td>
</tr>
<tr>
  <td>NLD</td>
  <td>34.247.24.245<br>
18.200.201.81<br>
54.220.138.65</td>
</tr>
<tr>
  <td>SJ</td>
  <td>54.212.167.17<br>
35.165.244.220<br>
44.235.171.179</td>
</tr>
</tbody>
</table>

## Updates and support {#support}

For the latest information, bookmark this page.

For status updates, you can [subscribe to receive them](https://experienceleague.adobe.com/en/docs/marketo/using/getting-started/things-to-know/system-status-notifications){target="_blank"} at the start and completion of the migration. You can also visit [status.adobe.com](https://status.adobe.com/){target="_blank"} during your migration window.

If you have any questions, contact Adobe Support via the Support portal in the Admin Console or [Experience League](https://experienceleague.adobe.com/en/support){target="_blank"}.

## FAQ {#faq}

**Where is the data stored?**

All Marketo user data is stored on Amazon Web Services (AWS). Marketo has migrated its infrastructure from owned physical data centers to AWS's enterprise-grade cloud platform.

**Where specifically is personal data stored?**

Personal data is stored in Amazon Aurora, AWS's fully managed relational database service. Aurora replicates data six ways across three separate Availability Zones within the AWS region to protect personal data against hardware failure, storage degradation, and localized infrastructure events.

**Who owns the storage environment?**

The storage infrastructure is owned and operated by Amazon Web Services (AWS). Adobe (Marketo) operates as a customer of AWS under a shared responsibility model: AWS is responsible for the security and availability of the underlying infrastructure, while Adobe is responsible for the security of the data and applications running within it.

**What are the full details on production, backup/DR locations, and storage technology?**

Marketo uses Amazon Aurora, a cloud-native relational database engine fully managed by AWS, as its primary database technology. Aurora decouples compute and storage, automatically replicating data six ways across three Availability Zones within the production region and requiring a quorum of four copies to confirm any write operation.

Aurora also performs continuous, automatic backups to Amazon S3 in real time, enabling Point-in-Time Recovery (PITR) to any second within the configured retention window.

At this time, Marketo's Aurora deployment operates within a single AWS region, without cross-region replication. Production data remains within the designated regional infrastructure, and disaster recovery is provided through Aurora's multi-AZ storage redundancy and continuous backups rather than geographic failover to a secondary region. This may be evaluated further as Marketo's AWS infrastructure matures.

**How are unsubscribes handled during the downtime?**

Standard and list-unsubscribes (from email clients) are still received, and they will be processed shortly after the migration.

**Are there any alternatives to pausing campaigns?**

Yes. If you want to prevent people from advancing but do not want to lose incoming data, consider these options:

* Add a Choice Step: Instead of disabling your campaign, leave it active but add a [Wait flow step](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/wait/wait-overview){target="_blank"} or an immediate "Do Nothing" step at the very top of the flow. Set a [Choice rule](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/use-add-choice-in-a-flow-step){target="_blank"} that directs your people into this paused state, then update the Choice rules when you are ready. 
* Remove from Flow: If people have already entered the campaign but you need to halt their progress, use the [Remove from Flow](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/remove-from-flow){target="_blank"} action to pull them out without permanently disabling the campaign's trigger. 
* Batch Alternative: Consider converting Trigger Campaigns to Batch Campaigns if you do not need instantaneous routing or responses and just want to process people overnight or at scheduled intervals.
