<!-- loio63638d012b3c4939b6671d1832543d3b -->

# FAQs for Administrators

Answers to common questions about administrative tasks during the use of SAP Advanced Financial Closing.

> ### Tip:  
> The sections below are collapsed by default. Consider using the search/find function of your device to search the page. Commands like [CTRL + F\] on Windows or [Command + F\] on macOS expand all collapsed sections automatically, thus making their content findable.



<a name="loio63638d012b3c4939b6671d1832543d3b__onboarding-initial-setup"/>

## Onboarding and Initial Setup



### How do I get started with SAP Advanced Financial Closing? What does the onboarding process look like?

SAP Advanced Financial Closing runs as a subscription on SAP Business Technology Platform. For **production tenants**, the easiest way to get started is the setup booster available in the SAP BTP cockpit. It automates most of the setup in a single guided workflow, including subaccount creation, role template assignments, API configuration, and the application subscription itself. See [Automated Setup for Production Tenant](../Automated-Setup/automated-setup-for-production-tenant-08b5486.md#loio08b54863254c43fda04b0726814e5506).

For **test tenants**, or wherever the booster isn't used, onboarding is done manually. The process begins when the person named as Contact Person IT in the contract receives an activation email from SAP BTP with a link to the SAP BTP cockpit. From there, the administrator creates a subaccount, enables Cloud Foundry, configures the required entitlements \(service plan: Standard — Application\), and subscribes to the application. An identity provider must also be available, either SAP Cloud Identity Services - Identity Authentication or a corporate identity provider configured as a proxy.

> ### Note:  
> Only one subscription to SAP Advanced Financial Closing per global account is permitted. The subdomain name chosen during subaccount creation is permanent and forms the access URL. It can't be changed after saving.

For more information, see [Onboarding](../Onboarding/onboarding-1987953.md) and [Technical Prerequisites](../Technical-Prerequisites/technical-prerequisites-13dbd04.md).



### Is there a faster way to set up SAP Advanced Financial Closing for production use?

Yes. The SAP BTP cockpit provides a dedicated booster called *Set Up SAP Advanced Financial Closing* that automates the initial setup of a production tenant in a single guided workflow. It handles subaccount creation, initial role template assignments, API configuration, application subscription, and SAP Audit Log service subscription. For SAP S/4HANA Cloud Public Edition systems registered in the subaccount's System Landscape, the Booster can also set up the communication system formation automatically.

> ### Note:  
> The booster covers production tenant setup only, test tenant setup still requires the manual onboarding procedure. Running the booster requires a Global Account Manager role on the global account that holds the AFC entitlement.

For more information, see [Automated Setup for Production Tenant](../Automated-Setup/automated-setup-for-production-tenant-08b5486.md#loio08b54863254c43fda04b0726814e5506).



### Which financial systems can I connect to SAP Advanced Financial Closing and how do the connection paths differ?

SAP Advanced Financial Closing supports connections to the following solutions:

-   SAP S/4HANA Cloud Public Edition
-   SAP S/4HANA Cloud Private Edition 2020 and all following releases
-   SAP S/4HANA 1809 SPS04 and higher; 1909 FPS02 and higher; 2020 and all following releases
-   SAP ERP 6.0, enhancement package 4 and higher
-   SAP Build Process Automation
-   SAP Accounting Automation by BlackLine
-   External financial systems

The connection path differs depending on the system type. SAP S/4HANA Cloud Public Edition connects directly cloud-to-cloud via OData services, with no cloud connector required. SAP S/4HANA Cloud Private Edition, SAP S/4HANA, and SAP ERP are on-premise or private-cloud systems and require the Cloud Connector as a secure tunnel. Connections to SAP ERP additionally require the SAP ERP connector for SAP Advanced Financial Closing, a separately licensed add-on. SAP Build Process Automation, SAP Accounting Automation by BlackLine, and external financial systems each have dedicated setup paths described in the administration guide.

> ### Note:  
> Some functions may be available only as of higher support packages or back-end releases.

For more information, see [Connectivity](../Connectivity/connectivity-200deae.md) and [Technical Prerequisites](../Technical-Prerequisites/technical-prerequisites-13dbd04.md).



<a name="loio63638d012b3c4939b6671d1832543d3b__connectivity-communication-systems"/>

## Connectivity and Communication Systems



### What does the destination do and how do I set it up for a connected system?

An SAP BTP destination is a named connection configuration stored in the SAP BTP cockpit that tells SAP Advanced Financial Closing where a communication system is located and how to authenticate with it. Every connected system requires its own destination entry. Once created, the destination's name is entered in the *Specify Communication Systems* app to register the system within SAP Advanced Financial Closing.

For more information, see the corresponding documentation:

-   [How to Create the Destination in the SAP BTP Cockpit](../Connectivity/how-to-create-the-destination-in-the-sap-btp-cockpit-6e94409.md) \(SAP S/4HANA Cloud Public Edition\)
-   [How to Create the Destination in the SAP BTP Cockpit](../Connectivity/how-to-create-the-destination-in-the-sap-btp-cockpit-5c2b2f0.md) \(SAP S/4HANA Cloud Private Edition, SAP S/4HANA\)
-   [How to Create the Destination in the SAP BTP Cockpit](../Connectivity/how-to-create-the-destination-in-the-sap-btp-cockpit-6ec6782.md) \(SAP ERP\)
-   [How to Create the Destination in the SAP BTP Cockpit](../Connectivity/how-to-create-the-destination-in-the-sap-btp-cockpit-3ba6624.md) \(SAP Build Process Automation\)
-   [How to Create the Destination in the SAP BTP Cockpit](../Connectivity/how-to-create-the-destination-in-the-sap-btp-cockpit-9633df8.md) \(SAP Accounting Automation by BlackLine\)
-   [How to Create the Destination in the SAP BTP Cockpit](../Connectivity/how-to-create-the-destination-in-the-sap-btp-cockpit-4916c1e.md) \(External Systems\)



### Do I need additional connectors to connect SAP Advanced Financial Closing to an on-premise system?

Yes. The Cloud Connector is required for all on-premise and private-cloud connections: SAP S/4HANA Cloud Private Edition, SAP S/4HANA, and SAP ERP. It's not required for SAP S/4HANA Cloud Public Edition, which connects directly. The Cloud Connector is installed and configured on customer infrastructure and acts as a secure tunnel between SAP BTP and the on-premise system.

For SAP ERP connections, the SAP ERP connector for SAP Advanced Financial Closing is also required in addition to the Cloud Connector.

For more information, see [Connectivity](../Connectivity/connectivity-200deae.md).



### What data is synchronized from my connected communication systems and how often does it happen?

Synchronization covers two data sets: **business configuration data** \(task models, task list models, folder models, task dependencies, and related assignments\) and **master data** \(organizational units, company codes, fiscal year variants, accounting principles, factory calendars, and ledgers\). Both sets are synchronized together; if an error occurs in one, the entire synchronization fails. Synchronization runs automatically once per day. An immediate synchronization can also be triggered from the *Monitor Communication Systems* app. If the connected system is not on the latest support package, automatic synchronization may run only once per week instead of daily.

> ### Note:  
> Data deleted in a communication system is marked as **orphaned** in SAP Advanced Financial Closing. Orphaned data can still be used in existing task lists that already reference it, but can't be assigned to new task list templates or task lists.

For more information, see [Synchronization of Communication Systems](../Connectivity/synchronization-of-communication-systems-a86348d.md).



### How do I monitor the health of connected communication systems and troubleshoot connection errors?

The *Monitor Communication Systems* app is the central tool for health monitoring. It shows an overall status per connected system and breaks down the health across different dimensions: Connection, Synchronization, Authentication, Scheduling, and Task Model Management. If no successful connection check is recorded for three consecutive hours, synchronization and scheduling are automatically paused until connectivity is restored. Dedicated troubleshooting guides are available for each status dimension.

For more information, see [Monitor Communication Systems](../System-Monitoring/monitor-communication-systems-a215069.md) and the underlying pages.



<a name="loio63638d012b3c4939b6671d1832543d3b__user-management-authorization"/>

## User Management and Authorization



### What's the difference between static roles and scoped user roles in SAP Advanced Financial Closing?

**Static roles** are SAP BTP role templates assigned to users via role collections in the SAP BTP cockpit. Their sole purpose is to make app tiles visible on the SAP Fiori launchpad, they are a prerequisite for accessing any app in SAP Advanced Financial Closing, but by they themselves grant no access to business objects such as task list templates, task lists, or tasks.

**Scoped user roles** are an internal concept of SAP Advanced Financial Closing managed in the *Manage User Roles* app. They control what a user can actually do with the data: create task list templates, process tasks, approve closing activities, and so on. By default, users have no access to any business objects even after a static role is assigned. An administrator must explicitly create scoped user roles and assign users to them. Both layers are always required together for end-user work in the core closing apps.

For more information, see [Static Roles for SAP Advanced Financial Closing](../User-Management/static-roles-for-sap-advanced-financial-closing-b92a241.md) and [User Access Management](../User-Management/user-access-management-d974847.md).



### What authorization scopes are available, and which one should I use for different user types?

There are four authorization scopes in SAP Advanced Financial Closing, each governing a distinct set of apps and actions:

-   *Task List Creation*: For users who build and manage task list templates and generate task lists. Covers the *Manage Closing Task Lists* app.
-   *Task Processing*: For users who run, process, and approve tasks during the financial close. Covers the *Process Closing Tasks* and *Approve Closing Tasks* apps as well as the reporting apps. Can be restricted by organizational unit or specific objects.
-   *Task Group Management*: For users who author and maintain task group templates. Access is always unrestricted within this scope.
-   *Task Model Management*: For users who maintain task model definitions in SAP Advanced Financial Closing. Can be restricted per connected communication system.

A user can hold roles in multiple scopes simultaneously. Additionally, you can grant access using direct user assignments. This way users can perform specific actions without being assigned a scoped user role.

For more information, see [User Access Management](../User-Management/user-access-management-d974847.md).



### How do I grant access to only specific task list templates or organizational units?

Depending on the authorization scope, you are able to restrict access to specific objects or organizational units through the scoped user role.

For more information, see [User Access Management](../User-Management/user-access-management-d974847.md).



### Can I manage user and role assignments automatically via an API instead of doing it manually in the user interface?

Yes. SAP Advanced Financial Closing exposes an SCIM API that supports automated management of users, user groups, and user-to-role assignments. The typical integration uses SAP Cloud Identity Services - Identity Authentication as the orchestration layer, which can synchronize user group memberships from an identity provider directly into SAP Advanced Financial Closing role assignments.

> ### Restriction:  
> User roles themselves cannot be created or modified via the API — they must be created in the *Manage User Roles* app first. Only roles where the *Exposed via SCIM Group* option has been enabled can be managed via the API. Additionally, if a role's assignments are managed via the API, manual changes made in the UI will be overwritten on the next synchronization run.

For more information, see [How to Manage User Access Using the SCIM API Provided](../Integration-Capabilities/how-to-manage-user-access-using-the-scim-api-provided-49376ed.md).



<a name="loio63638d012b3c4939b6671d1832543d3b__business-configuration"/>

## Business Configuration



### What are company code groups and when do I need to create them?

Company code groups are named groupings of company codes, organized within one of four provided **grouping characteristics**. What each characteristic represents \(for example, "Region" or "Business Unit"\) is defined by your organization. Within a single characteristic, each company code can belong to only one group, but the same company code can be assigned to one group in each of the four characteristics independently.

Company code groups are used by the *Organizational Unit View* reporting apps to display financial close progress at the group level, making reporting independent of country/region assignments. They are not required for the *Task View* reporting apps. Groups are created and managed in the *Manage Company Code Groups* app.

For more information, see [Company Code Groups](https://help.sap.com/viewer/b3f5b9cf1ab7498fad5b6f297013d65a/SHIP/en-US/d673a87cfa484a35a241b3eadc7ba815.html "Understand how company code groups work.") :arrow_upper_right:.



### How do I configure email notifications for the financial close? Who sets them up and how?

Email notifications are configured by administrators in the *Manage Email Notification Configurations* app. Here, named notification configurations are created that define which scenarios trigger emails and whether they go to users responsible, processing users, or interested users. Once created, a configuration must be assigned to a task list template, task list, or individual task to take effect. End users can only control their personal email opt-in preference in their personal settings; they cannot change which scenarios are configured or who receives them.

Related compliance settings - such as anonymizing names in notification emails and configuring the reminder lead time before a task's planned end time - are managed separately in the *Manage Compliance Settings* app.

For more information, see [How to Manage Email Notification Configurations](../Business-Configuration/how-to-manage-email-notification-configurations-c4e2569.md) and [How to Manage Compliance Settings](../Business-Configuration/how-to-manage-compliance-settings-835ce12.md).



### Can I require users to enter a comment or reason when changing a task status?

Yes. The *Manage Status Change Settings* app lets administrators define rules that control whether a comment is *Mandatory*, *Optional*, or *Hidden* for manual task status changes. Rules are created per task type and target status, and can be set separately for production and non-production task lists. A general rule using the value *All* for task type or target status applies broadly; more specific rules take priority over general ones. If no rule covers a particular status change, the default behavior is that a comment is mandatory.

For more information, see [How to Manage Status Change Settings](../Business-Configuration/how-to-manage-status-change-settings-8f47d32.md).



### How do I configure automatic task list archiving? Can I set different archiving times by closing type?

Archiving times are configured in the *Manage General Settings* app. You can define the number of months of inactivity after which task lists are automatically archived, with separate values for production and non-production task lists per closing type. The default values delivered by SAP are the maximum values allowed: six months for Month-End and Special-End closing, nine months for Quarter-End closing, and 18 months for Year-End closing \(all for production task lists\); non-production task lists default to three months across all closing types. Task lists with the status *Obsolete* are always archived after one month, regardless of these settings.

For more information, see [How to Manage General Settings](../Business-Configuration/how-to-manage-general-settings-a4be7f7.md).



<a name="loio63638d012b3c4939b6671d1832543d3b__integration-capabilities"/>

## Integration Capabilities



### How do I integrate SAP Advanced Financial Closing with SAP Task Center so users see their tasks in one inbox?

The integration surfaces task approval and task rejection actions from SAP Advanced Financial Closing in the SAP Task Center unified inbox. It requires configuring a custom SAP Cloud Identity Services - Identity Authentication setup that supports global user IDs — the default identity provider does not support this. Two setup paths exist: one for when SAP Advanced Financial Closing and SAP Task Center share the same SAP BTP subaccount, and one for when they are in separate subaccounts.

> ### Note:  
> Only users who are directly assigned to tasks \(individually or via a user group\) see tasks in SAP Task Center. Substitutes cannot approve or reject tasks via SAP Task Center and must act directly in SAP Advanced Financial Closing. The initial synchronization covers only the last three months of tasks.

For more information, see [SAP Task Center Integration for SAP Advanced Financial Closing](../Integration-Capabilities/sap-task-center-integration-for-sap-advanced-financial-closing-625bfc3.md) and [Supported Use Cases](../Integration-Capabilities/supported-use-cases-dc59212.md).



<a name="loio63638d012b3c4939b6671d1832543d3b__monitoring-security-data"/>

## Monitoring, Security, and Data Management



### Where do I find logs for errors in my SAP Advanced Financial Closing system? What's the difference between the different log types?

SAP Advanced Financial Closing provides different logging mechanisms, each serving a different purpose:

-   The *Change Log* app tracks changes made to task list templates, task lists, and tasks by business users, what was changed, by whom, and when.

    Changes to task models, task model types, and job variants are tracked in the *Task Model Change Log* app.

-   The *Monitor Business Logs* app is targeted at administrators and shows technical processing events and errors; synchronization results, scheduling issues, and communication system connectivity problems. Business logs are automatically deleted after 30 days.
-   The *SAP Audit Log service* records security-relevant events such as malware detection during file uploads, SAP support access, and deletion of communication systems or task lists. The default retention period is 90 days, but a custom retention period can be configured.

For more information, see [Logging](../Monitoring-and-Troubleshooting/logging-57375b8.md) and [Audit Log Integration](../Security/audit-log-integration-5839c73.md).



### What personal data does SAP Advanced Financial Closing process? How do I handle deletion requests?

SAP Advanced Financial Closing is not primarily a personal data system. The personal data it processes is limited to user-identifying information used for authentication, messaging, and audit logging: user ID, full name, and contact information \(email address, phone number, department\). SAP acts as a data processor under GDPR; the customer organization is the data controller and is responsible for ensuring a valid legal basis for processing.

> ### Note:  
> If an email address is used as the user ID in the identity provider, it appears in audit logs. Using a pseudonym \(such as a GUID\) as the user ID is recommended to minimize personal data exposure. When a user is deleted from SAP Advanced Financial Closing, their data is deleted immediately, there is no retention period for deleted users. For audit purposes, SAP Advanced Financial Closing retains data for at least ten years. Audit logs written via the SAP Audit Log service are retained for 90 days by default; configure a custom retention period in your SAP BTP subaccount to meet your compliance requirements.

For more information, see [Data Protection and Privacy](../Data-Management/data-protection-and-privacy-a880a97.md) and [Deletion of Personal Data](../Data-Management/deletion-of-personal-data-aeaafcc.md).



### What happens when I unsubscribe from SAP Advanced Financial Closing? What data is deleted?

Unsubscribing is initiated in the SAP BTP cockpit by deleting the SAP Advanced Financial Closing subscription entry. This permanently deletes all tenant data, including task list templates and task lists, all ongoing closing processes and approvals, attachments not maintained in connected communication systems, and all configuration and business logging data. If an SAP Advanced Financial Closing API instance exists, it must also be deleted separately.

> ### Caution:  
> This action cannot be undone. Once the subscription is deleted, re-subscribing to the same tenant is no longer possible and deleted data cannot be recovered. A subscription to a new tenant is possible at any time as long as the contract is valid.

For more information, see [Offboarding](../Offboarding/offboarding-e2312ef.md).



## Troubleshooting



### *Job* tasks have stopped being scheduled automatically. What should I check first?

The most common cause is that SAP Advanced Financial Closing has automatically suspended scheduling because no successful connection check was recorded for three consecutive hours. When this happens, the communication system shows status *Paused* in the *Monitor Communication Systems* app. Resolving the underlying connection issue restores scheduling automatically; tasks that are already in the queue are not lost.

For more information, see [Monitor Communication Systems](../System-Monitoring/monitor-communication-systems-a215069.md) and [How to Tackle Connection Issues](../System-Monitoring/how-to-tackle-connection-issues-7b0898e.md).



### The connection to a communication system shows *Error*. How do I diagnose it?

Open the *Monitor Communication Systems* app to see the last connection check time, the current status, and the error detail. Four layers can be the source of a connection error:

-   Destination Service
-   Connectivity Service
-   Cloud Connector
-   ABAP back-end connectivity

The resolution path depends on which layer is failing.

For more information, see [How to Tackle Connection Issues](../System-Monitoring/how-to-tackle-connection-issues-7b0898e.md).



### Synchronization is showing *Error* or *Paused*. What do these statuses mean and what should I do?

*Error* means the last synchronization run failed. Open the synchronization log, identify the failing entity, fix the issue, and choose *Synchronize Now* to retry.

*Paused* means synchronization was automatically suspended because of a connection failure; the connection must be restored before sync can resume. Business configuration data and master data are synchronized together; if one fails, both fail.

For more information, see [How to Tackle Synchronization Issues](../System-Monitoring/how-to-tackle-synchronization-issues-ed8c4ec.md) and [Synchronization of Communication Systems](../Connectivity/synchronization-of-communication-systems-a86348d.md).



### What should I check in the business logs when a synchronization fails?

The *Monitor Business Logs* app shows a detailed log per synchronization run with per-entity error messages; for example, destination configuration issues, ABAP authorization errors, timeouts, OData endpoint problems, or cyclic task dependencies in the communication system. Check these logs before opening an SAP Support ticket. Business logs are deleted after 30 days.

For more information, see [Logging](../Monitoring-and-Troubleshooting/logging-57375b8.md) and [Synchronization Business Logs](../Connectivity/synchronization-business-logs-c4a31b9.md).



### The authentication status for a communication system shows as *Expired*. How do I restore the connection?

An expired certificate disrupts connections for communication systems using certificate-based authentication. Recovery involves three checks:

1.  Update the certificate validity in the SAP BTP cockpit and enable automatic renewal
2.  Verify the technical communication user assignment in the communication arrangement \(scenario ID: SAP\_COM\_0566\)
3.  Verify the certificate attached to the communication user

Enabling automatic renewal prevents the issue from recurring.

For more information, see [How to Tackle Authentication Issues](../System-Monitoring/how-to-tackle-authentication-issues-e2958d9.md).



### The scheduling queue shows overdue entries. What do I need to do?

A scheduling entry becomes overdue immediately for tasks with the *Start Immediately* setting, or 15 minutes before planned start for task with the *Start at Specific Time* setting. If the system is working through a large queue, no action is needed, entries resolve in order. If entries are stuck in *Scheduling in Preparation*, check for a connection issue or an unexpected start mode configuration. Tasks in *Scheduling in Preparation* haven't yet been triggered in the connected system and can still be cancelled and retried in SAP Advanced Financial Closing.

For more information, see [How to Tackle Scheduling Issues](../System-Monitoring/how-to-tackle-scheduling-issues-3f7687a.md).



### What happens to tasks in the queue when a communication system becomes unavailable?

Tasks that are already in the scheduling queue are not lost, they're processed once the system comes back online. Jobs that had already started may complete during the downtime or fail, with their status reported back to SAP Advanced Financial Closing after the system is restored. Manual scheduling actions are not automatically retried and require an explicit retry after the system is available again.

For more information, see [Communication System Unavailable - No Restore Required](../Connectivity/communication-system-unavailable-no-restore-required-727d2ee.md).



### The task model management status is showing as *Error*. What does that mean?

This error indicates a mismatch: either the *Task Model Management Allowed* setting in SAP Advanced Financial Closing doesn't match what the connected system type actually supports or back-end database table settings in the communication system are inconsistent. Depending on which applies, the setting can be corrected in the *Specify Communication Systems* app, or the back-end tables must be corrected in the connected system.

For more information, see [How to Tackle Task Model Management Issues](../System-Monitoring/how-to-tackle-task-model-management-issues-18301a9.md).



### Some data from a connected system is no longer available for new assignments. What does *Orphaned* mean?

When data, such as a task model, organizational unit, or factory calendar, is deleted in the connected communication system, SAP Advanced Financial Closing marks the corresponding entry as *Orphaned* after the next synchronization. Orphaned data remains usable in task list templates and task lists that already reference it, but can no longer be assigned to new ones.

For more information, see [Synchronization of Communication Systems](../Connectivity/synchronization-of-communication-systems-a86348d.md).



### How can I be notified proactively when a communication system has issues?

SAP Advanced Financial Closing supports three notification scenarios for communication system issues:

-   *Certificate Near Expiration* \(30-day advance warning\)
-   *Connection Error* \(within 20 minutes of detection\)
-   *Master Data Synchronization Error* \(upon detection\)

These scenarios are configured per communication system in the *Specify Communication Systems* app and can be routed to individual users or user groups.

For more information, see [How to Set Up Notifications About Communication System Errors](../System-Monitoring/how-to-set-up-notifications-about-communication-system-errors-835b2a2.md).

