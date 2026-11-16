<!-- loio105dd8f0aafc46ce98f7ac0515bf106b -->

# How to Set Up Certificate-Based Authentication

Create a destination certificate in the SAP BTP cockpit to enable certificate-based authentication for the connection between SAP Advanced Financial Closing and your external communication system.



## Prerequisites

-   You have administrator access to your SAP BTP subaccount.

-   You're authorized to maintain authentication information in your external system.

-   Your external communication system must support certificate-based authentication.




## Context

For external systems, you set up the connection between SAP Advanced Financial Closing and your system manually. You need to create the certificate in the SAP BTP cockpit and then apply it to your authentication type.



## Procedure

**Creating the Certificate**

1.  Open the SAP BTP cockpit and navigate to your subaccount.

2.  In the left navigation panel, choose *Connectivity* \> *Destination Certificates*.

3.  Choose *Create* and provide the following information:


    <table>
    <tr>
    <th valign="top">

    Field
    
    </th>
    <th valign="top">

    What to Enter
    
    </th>
    </tr>
    <tr>
    <td valign="top">
    
    *Name*
    
    </td>
    <td valign="top">
    
    Enter a meaningful name for the certificate.

    You will need to reference this name when configuring the destination.
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    *Generation Service* \(read-only field\)
    
    </td>
    <td valign="top">
    
    `SAP Certificate Service`
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    *File Extension*
    
    </td>
    <td valign="top">
    
    Select `PEM`.

    Only PEM format is supported for the connection to SAP Advanced Financial Closing.
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    *Validity*
    
    </td>
    <td valign="top">
    
    Enter a time frame as you wish.
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    *Automatic Renewal*
    
    </td>
    <td valign="top">
    
    We recommend that you choose `Yes`.

    In that case the certificate is renewed automatically before it expires. The integration continues to work even after renewal.
    
    </td>
    </tr>
    </table>
    
4.  Save the certificate.

5.  Choose *Export* to download the certificate to your local machine.


**Assigning the Certificate in the External System**

6.  In your external system, assign the certificate to your authentication method.

    > ### Caution:  
    > If you had previously connected your communication system to SAP Advanced Financial Closing using a user/password authentication and you're now simply **switching** to the certificate-based authentication, you also need to adjust the authentication information in the destination. You don't need to create a new destination, since you would've done that during the initial connection setup, but you need to adjust the information.
    > 
    > For more information, see [How to Create the Destination in the SAP BTP Cockpit](how-to-create-the-destination-in-the-sap-btp-cockpit-6e94409.md). In the table there, you'll find the information that you need to maintain for certificate-based authentication.




## Results

You have now created the certificate in the SAP BTP cockpit and assigned it to the corresponding authentication method of your external system. The connection between SAP Advanced Financial Closing and your external system is now secured using client certificate authentication.



## Next Steps

-   If you've switched from user/password-based authentication to certificate-based authentication and you've confirmed that the certificate-based communication works, it's recommended that you remove the password authentication from the technical communication user. This ensures a clean authentication setup.
-   To monitor the certificate status and validity, open the *Monitor Communication Systems*. You can also set up a *Certificate Near Expiration* notification scenario in the *Specify Communication Systems* to receive alerts when the certificate is approaching its expiration date.

    For more information on these two topics, see these pages:

    -   [Monitor Communication Systems](../System-Monitoring/monitor-communication-systems-a215069.md)
    -   [How to Set Up Notifications About Communication System Errors](../System-Monitoring/how-to-set-up-notifications-about-communication-system-errors-835b2a2.md)


**Parent topic:**[External Systems](external-systems-9ca3083.md "Connect to your external financial system to retrieve information about organizational units, the factory calendar, and so on.")

**Next:**[How to Install and Configure the Cloud Connector for On-Premise Systems](how-to-install-and-configure-the-cloud-connector-for-on-premise-systems-13b0b26.md "If you want to connect to an external on-premise system, you need to install and configure the Cloud Connector as additional software.")

**Previous:**[How to Create the Destination in the SAP BTP Cockpit](how-to-create-the-destination-in-the-sap-btp-cockpit-4916c1e.md "Create a destination for your external system in your SAP BTP cockpit.")

