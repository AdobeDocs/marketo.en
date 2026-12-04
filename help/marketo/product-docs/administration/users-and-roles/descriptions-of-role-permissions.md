---
unique-page-id: 6848747
description: Reference list of all role permissions in Marketo, including Access Admin, Access API, and other permission groups you can assign when creating or editing roles.
title: Descriptions of Role Permissions
exl-id: 00963cd9-2d53-455f-bc6f-42a573468ff9
feature: Users and Roles
TQID: https://experienceleague.adobe.com/3n-kUApPaDh4HNYgYPGgo94S04tjxqrTgA7UxdwY1h4
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: d65b4a73-87a3-4d56-b638-74e74d9939ce
    internal-label: Design Studio
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: a8c137b3-8aa5-433e-bdc9-0a216c2a11c1
    internal-label: Custom activities
  - id: ea4e3ff5-e7b9-4b4c-a5a0-dc27cc3f4275
    internal-label: Custom objects
  - id: f5e85a9b-a883-40d0-8759-f3651efb32e9
    internal-label: Field management
  - id: f7d2c504-7d5f-4a94-b77e-7fce7ef46c22
    internal-label: Audit trail
  - id: fc5c4f1e-5467-43ac-94e9-0acfa71c517d
    internal-label: Users and roles
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Descriptions of Role Permissions {#descriptions-of-role-permissions}

Below is a list of all available permissions that you can assign to your roles. Permissions are generally associated with specific functional areas inside Marketo and can help you control what areas and functionality different users have access to.

Some additional information about permissions:

* The "Access" permission gives a role permission to view and sometimes edit that part of the application.
* For a role to have access to the sub-permissions ("Create", "Delete", etc.), that role must have "Access" permission to that part of the application. For example, if you want to give someone permission for Edit Campaigns, they must have overall permission to Access Marketing Activities.
* You may be able to see actions or assets that you do not have permission to use. However, if you try to access them, you will see a message warning you about your limited access.

## Available Permissions {#available-permissions}

When you [create or edit a role](/help/marketo/product-docs/administration/users-and-roles/managing-user-roles-and-permissions.md), you can select which of the following permissions to allow for that role by checking the appropriate boxes.

![](assets/descriptions-of-role-permissions-1.png)

## Access Admin  {#access-admin}

View and make changes to settings in the My Account section of Admin.

* Access Adobe Connect - Gives users access to the Adobe Connect screen
* Access Adobe Experience Manager - Gives users access to the Adobe Experience Manager screen
* Access Adobe Organization Mapping - Gives users access to the Adobe Organization Mapping screen
* Access Admin Audit Trail - Gives users access to the Admin Audit Trail screen
* Access Access Audit Trail - Gives users access to Access Audit Trail
* Access Audit Trail - Gives users access to both Asset Audit Trail and Admin Audit Trail
* Access CAPTCHA - Access to the CAPTCHA screen
* Access Channels - Gives users access only to modify the Channel tag, not other custom tags
* Access Communication Limit - Gives users access to enable a communication limit in Admin
* Access CRM - Gives users access to the CRM, such as [!DNL Salesforce] or [!DNL Microsoft Dynamics], in Admin
* Access `Data.com` - Gives users access to the Data.com flow action
* Access Email Admin - Gives users access to Email Admin, to change default settings, such as unsubscribe and branding domains
* Access Event Partners - Gives users access to LaunchPoint in Admin
* Access Experience Cloud Audience Sharing - Gives users access to sync an audience From Adobe Experience Cloud to Marketo Engage
* Access Field Management - Gives users access to Field Management in Admin
* Access File Upload - Gives users the ability to upload images and files to the Design Studio
* Access Landing Pages - Gives users access to Landing Pages in Admin
* Access Location - Gives users access to Location in Admin for setting default language, locale, time zone, and currency
* Access Login History - Gives users access to User Login History in Audit Trail
* Access Login Settings - Gives users access to Login Settings in Admin for Security, IP Restrictions, and Smart List Report settings
* Access New Experience - Gives users access to the New Experience screen
* Access Marketo Custom Activity - Gives users access to Marketo Custom Activities in Admin
* Access Marketo Custom Object - Gives users access to Marketo Custom Objects in Admin
* Access [!DNL Munchkin] - Gives users access to [!DNL Munchkin] in Admin, for setting tracking code, person tracking, and enabling API configuration
* Access Predictive Audiences - Gives users access to the Predictive Audiences screen
* Access Revenue Cycle Analytics - Gives users access to Revenue Cycle Analytics in Admin, for setting Sync Summary and Attribution
* Access Roles - Gives users access to manage and edit roles, but not users
* Access Sales Insight - Gives users access to manage Sales Insight in Admin, for setting Status, API Configuration, Person Scoring, and other settings
* Access Single Sign-on - Gives users access to manage Single Sign-on in Admin, for enabling SAML and working with SAML settings and Redirect Page URLs
* Access Smart Campaign - Gives users access to Smart Campaign in Admin, for restricting limits on qualified people
* Access SOAP API - Gives users access to manage SOAP APIs in Web Services in Admin
* Access Tags - Gives users access to all custom tags except the Channel tag
* Access Treasure Chest - Gives users access to the experimental features in the Treasure Chest in Admin
* Access Users - Gives users access to edit and manage users (but not roles) in Admin
* Access Webhooks - Gives users access to Webhooks in Admin, for setting details and Response Mappings
* Access Workspaces and Partitions - Gives users access to create, edit, and delete Workspaces and Partitions in Admin

## Access API  {#access-api}

Gives users with the **API Only** **Role** access to the individual APIs listed below.

* Access User Management API
* Activate Campaign
* Approve Assets
* Deactivate Campaign
* Execute Campaign
* Read-Only Activity
* Read-Only Activity Metadata
* Read-Only Assets
* Read-Only Campaign
* Read-Only Company
* Read-Only Custom Object
* Read-Only Custom Object Type
* Read-Only Named Account
* Read-Only Named Account List
* Read-Only Opportunity
* Read-Only Person
* Read-Only Platform Insight Metrics
* Read-Only Redirect Rules
* Read-Only Sales Person
* Read-Write Activity
* Read-Write Activity Metadata
* Read-Write Assets
* Read-Write Campaign
* Read-Write Company
* Read-Write Custom Object
* Read-Write Named Account
* Read-Write Named Account List
* Read-Write Opportunity
* Read-Write Person
* Read-Write Redirect Rules
* Read-Write Sales Person
* Read-Write Schema Custom Field
* Read-Write Schema Standard Field

## Access Analytics {#access-analytics}

Gives users access to the Analytics tabs, Email Insights, reports, and the three items below, unless they are unchecked.

* Access Revenue Explorer - Unchecking removes user's access to Revenue Explorer
* Create Report - Gives users access to create, clone, read, update, and move Report assets in Analytics and Marketing Activities, as well as Revenue Cycle Modeler assets
* Delete Report - Unchecking removes user's ability to delete reports
* Export Analytics Data - Unchecking removes user's ability to export Analytics data

## Access Calendar Presentations {#access-calendar-presentations}

Gives users access to Calendar presentations - enables display of the Presentations button at the bottom.

* Edit Calendar Presentations - Enables users to edit presentations in Calendar

## Access Design Studio {#access-design-studio}

Gives users access to the Design Studio tab and view of the tree, but not to details.

* Access Email
  * Edit Email - Gives users permission to edit, create, and clone emails
    * Make and Edit Operational Emails - Gives users permission to create and/or edit operational emails. See: [Make an Email Operational](/help/marketo/product-docs/email-marketing/general/functions-in-the-editor/make-an-email-operational.md)

    * Approve Email - Enables users to approve emails.
    * Delete Email - Enables users to delete emails.
    * Set Branded Domain - Enables users to work with branding domains. See: [Add an Additional Branding Domain](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/add-an-additional-branding-domain.md)

* Access Email Template

  * Approve Email Template
  * Delete Email Template
  * Edit Email Template - Edit, create, and clone email templates

* Access Form

  * Approve Form
  * Delete Form
  * Edit Form - Edit, create, and clone forms

* Access Image

  * Delete Image
  * Upload Image

* Access Landing Page

  * Approve Landing Page
  * Delete Landing Page
  * Edit Landing Page - Edit, create, and clone landing pages

* Access Landing Page Template

  * Approve Landing Page Template
  * Delete Landing Page Template
  * Edit Landing Page Template - Edit, create, and clone landing page templates

* Access Snippet

  * Approve Snippet
  * Delete Snippet
  * Edit Snippet

* Access Social App

  * Approve Social App
  * Delete Social App
  * Edit Social App

## Access Database {#access-database}

View the database as well as view and edit smart/static lists.

* Access Segmentation

  * Approve Segmentation
  * Delete Segmentation
  * Edit Segmentation

* Delete Person
* Create List
  * Access to create a list asset in Database and Marketing Activities
  * Access to create a Smart List asset in Database and Marketing Activities
* Delete List
* Edit Person - Prevents manual editing and running single flow steps; you can still edit people by running campaigns against them
* Export Person - Export spreadsheets from your database lists
* Import Custom Object
* Import List
* Merge People
* Run Single Flow Actions - Enables users to run **Change Data Value** flow step on people from the database

* View Opportunity Data - Hides the opportunity info on the person detail page

## Access Marketing Activities {#access-marketing-activities}

View the Marketing Activities tab, campaigns, and campaign folders.

* Access SMS Message

  * Approve SMS Message
  * Delete SMS Message
  * Edit SMS Message

* Access Push Notification

  * Approve Push Notification
  * Delete Push Notification
  * Edit Push Notification

* Access Awards
* Activate Trigger Campaign
* Approve Email Program
* Clone Marketing Asset
* Delete Marketing Asset
* Edit Campaign Restrictions
* Edit Marketing Asset
* Export Campaign Activity
* Import Program
* List Import
* Schedule Batch Campaign

## Targeting and Personalization {#targeting-and-personalization}

* Administer Web Personalization
* CRE Campaign Editor
* CRE Campaign Launcher
* Web Campaign Editor
* Web Campaign Launcher

Workspace Administration

* Admin access for a specific Workspace (only if you have Workspaces enabled)
* Move assets between Workspaces (only if you have Workspaces enabled)
