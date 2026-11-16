<!-- loio6e1af2743721420782fcb82472c9ce86 -->

# Overview

Get an overview of SAP Advanced Financial Closing.



<a name="loio6e1af2743721420782fcb82472c9ce86__section_ur1_hlm_scb"/>

## About This Guide

This administration guide describes the steps you need to perform as an administrator to set up and run SAP Advanced Financial Closing. It covers application-specific information only. For general information about SAP Business Technology Platform \(SAP BTP\), see the [documentation on the SAP Help Portal](https://help.sap.com/docs/BTP?locale=en-US).

This guide addresses the following target audience:

-   System administrators

-   Accounting experts

-   Accounting managers




<a name="loio6e1af2743721420782fcb82472c9ce86__section_ow4_5lm_scb"/>

## About SAP Advanced Financial Closing

SAP Advanced Financial Closing supports you in planning, processing, monitoring, and analyzing financial closing tasks for the entities of your group. For more information about using the functions and features provided, see the [user guide](https://help.sap.com/viewer/b3f5b9cf1ab7498fad5b6f297013d65a/SHIP/en-US/239ab375e0334c149082cc6851644e8b.html "Provides details about the changes made in each version of this document.") :arrow_upper_right:.

SAP Advanced Financial Closing is an SAP BTP application that runs in an SAP BTP subaccount. The SAP BTP subaccount is associated with an SAP BTP global account. Your organization may have several SAP BTP global accounts. Please clarify with your sales representative in which SAP BTP global account your entitlement to SAP Advanced Financial Closing should be contained. If you have no previous SAP BTP global account, a new one needs to be created. Your sales representative will assist you.

The following graphic shows a high-level architecture. The solution is an application on SAP BTP in the Cloud Foundry environment, which you can connect to SAP S/4HANA Cloud Public Edition, SAP S/4HANA Cloud Private Edition, SAP S/4HANA, or SAP ERP as your financial communication systems. The integration scenario to SAP systems uses OData services for SAP S/4HANA Cloud Public Edition, SAP S/4HANA Cloud Private Edition, and SAP S/4HANA systems, and a REST service for SAP ERP systems. SAP HANA is used as a database, and attachments are stored in the Object Store service on SAP Platform. You must have an identity provider \(IdP\) to be able to configure your user management.

![The architecture of SAP Advanced
                                                  Financial Closing
							consists of several components: Identity provide either through SAP or
							by the customer; SAP BTP
							subaccount with front end, back end, and database components; customer
								SAP BTP
							subaccount providing connectivity, security, and the subscription to
								SAP Advanced
                                                  Financial Closing;
							communication system.](images/AFC_High-Level_Architecture_Diagram_726b4eb.png)

-   **[Data Flow from and to SAP Advanced Financial Closing](data-flow-from-and-to-sap-advanced-financial-closing-56103b0.md "Understand the data flow between SAP Advanced
                                                  Financial Closing and connected financial communication
		systems.")**  
Understand the data flow between SAP Advanced Financial Closing and connected financial communication systems.
-   **[Language Scope](language-scope-4f635b9.md "See in which languages SAP Advanced
                                                  Financial Closing is available.")**  
See in which languages SAP Advanced Financial Closing is available.

**Related Information**  


[Data Flow from and to SAP Advanced Financial Closing](data-flow-from-and-to-sap-advanced-financial-closing-56103b0.md "Understand the data flow between SAP Advanced Financial Closing and connected financial communication systems.")

[Language Scope](language-scope-4f635b9.md "See in which languages SAP Advanced Financial Closing is available.")

