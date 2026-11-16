<!-- loio625bfc3f35b24b2ba102384c691f3a32 -->

# SAP Task Center Integration for SAP Advanced Financial Closing

To use SAP Task Center together with your SAP Advanced Financial Closing subaccount, you need to configure a custom Identity Authentication service that supports global user IDs.



<a name="loio625bfc3f35b24b2ba102384c691f3a32__section_ltx_tjc_gzb"/>

## Use

SAP Task Center requires recipients of forms to be defined as global user IDs \(as individual users or as members of groups\).

The default identity provider does not support global user IDs. To use these IDs, you configure a trust relationship with a custom identity provider based on SAP Cloud Identity Services - Identity Authentication as the identity provider. This is the identity provider that you also use to manage access to the SAP Task Center application.

Depending on whether you want to set up this integration as customer-managed or as SAP-managed using formations in SAP BTP cockpit, the configuration procedure differs slightly. Find more information on the following pages:

-   **[Supported Use Cases](supported-use-cases-dc59212.md "Overview of the SAP Advanced
                                                  Financial Closing use
		cases supported by SAP Task
                                                  Center.")**  
Overview of the SAP Advanced Financial Closing use cases supported by SAP Task Center.
-   **[SAP-Managed Setup of SAP Task Center Integration](sap-managed-setup-of-sap-task-center-integration-e32b194.md "Use a formation in SAP BTP cockpit to connect SAP Advanced
                                                  Financial Closing with SAP Task
                                                  Center.")**  
Use a formation in SAP BTP cockpit to connect SAP Advanced Financial Closing with SAP Task Center.
-   **[Customer-Managed Setup of SAP Task Center Integration](customer-managed-setup-of-sap-task-center-integration-34c8eae.md "Set up the integration between SAP Advanced
                                                  Financial Closing and SAP Task
                                                  Center by manually configuring authentication and destinations in SAP BTP cockpit.")**  
Set up the integration between SAP Advanced Financial Closing and SAP Task Center by manually configuring authentication and destinations in SAP BTP cockpit.

