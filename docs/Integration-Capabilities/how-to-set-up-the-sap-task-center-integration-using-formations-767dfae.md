<!-- loio767dfae87c754fcc8b509d654ef0be7a -->

# How to Set Up the SAP Task Center Integration Using Formations

Create a formation in SAP BTP cockpit to establish connectivity between SAP Advanced Financial Closing and SAP Task Center.



## Prerequisites

-   Your SAP Advanced Financial Closing tenant uses SAP Cloud Identity Services - Identity Authentication for authentication.

    If this isn't the case yet, you can find information about a possible migration under [Switch to SAP Cloud Identity Services - Identity Authentication](../Technical-Prerequisites/switch-to-sap-cloud-identity-services-identity-authentication-f3cc8f5.md).

-   You have an SAP-managed SAP Task Center instance.

-   Your global account in SAP BTP cockpit has the following systems registered:

    -   SAP Advanced Financial Closing
    -   SAP Task Center
    -   SAP Cloud Identity Services - Identity Authentication




## Procedure

1.  Go to your global account in SAP BTP cockpit.

2.  Go to *System Landscape* \> *Formations*.

3.  Choose *Create Formation*.

    1.  Under *Formation Name*, enter a name for the formation.

    2.  For *Formation Type*, select *Integration with SAP Task Center*.

    3.  Choose *Next Step*.

    4.  In the *Include Systems* step, select all systems relevant for this formation. For this integration, you need to select three systems, one system from each of the following system types:

        -   SAP Advanced Financial Closing
        -   SAP Task Center
        -   SAP Cloud Identity Services - Identity Authentication

        > ### Tip:  
        > Use the *System Type* filter to narrow down the available systems. Filter for several system types at the same time: *SAP Advanced Financial Closing*, *SAP Cloud Identity Services*, and *SAP Task Center*.

    5.  Choose *Next Step*

    6.  Review the settings and confirm by choosing *Create*.





## Results

The formation is created and establishes connectivity between SAP Advanced Financial Closing and SAP Task Center. SAP Task Center automatically creates a destination that represents SAP Advanced Financial Closing as a task provider.



## Next Steps

1.  To confirm that the connection is working, open the SAP Task Center Administration view, go to the new SAP Advanced Financial Closing connector, and check that all entries show as *OK* in the *Job Status* column.
2.  A user that is responsible for the approval of a task can also verify that the integration works by checking in SAP Task Center whether tasks are available.

    > ### Note:  
    > For this check to be possible, tasks assigned to this user must be ready for the approval step.


