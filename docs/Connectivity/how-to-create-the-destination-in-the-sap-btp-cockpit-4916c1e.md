<!-- loio4916c1ea4a654ee9baf076f0d4e7cb52 -->

# How to Create the Destination in the SAP BTP Cockpit

Create a destination for your external system in your SAP BTP cockpit.



<a name="loio4916c1ea4a654ee9baf076f0d4e7cb52__prereq_bx5_mfb_5qb"/>

## Prerequisites

-   You have already completed the onboarding process as described under [Onboarding](../Onboarding/onboarding-1987953.md).
-   You have prepared the integration of your external system with SAP Advanced Financial Closing as described on these pages:

    -   [Integration with External Systems](../Integration-Capabilities/integration-with-external-systems-90573ae.md)
    -   [How to Set Up an Integration with an External System for SAP Advanced Financial Closing](../Integration-Capabilities/how-to-set-up-an-integration-with-an-external-system-for-sap-advanced-financial-closing-6db4864.md)

    .




## Procedure

1.  Open your SAP BTP cockpit.

2.  Create a destination in your SAP BTP cockpit. For more information, see [Managing Destinations](https://help.sap.com/docs/CP_CONNECTIVITY/cca91383641e40ffbe03bdc78f00f681/84e45e071c7646c88027fffc6a7bb787.html).

    Enter the following information in the destination configuration:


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
    
    Specify a name for the destination configuration.
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    *Type*
    
    </td>
    <td valign="top">
    
    `HTTP` 
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    *URL*
    
    </td>
    <td valign="top">
    
    Enter the back-end URL of the external communication system.

    `<URL_OF_EXTERNAL_SYSTEM>`

    > ### Note:  
    > Systems with proxy type *Internet* must start with `https://`.
    > 
    > Systems with proxy type *OnPremise* must start with `http://`.
    > 
    > The proxy type is explained in the next row just below.


    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    *Proxy Type*
    
    </td>
    <td valign="top">
    
    -   `Internet`
    -   `OnPremise` \(for external on-premise systems only\)


    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    *Authentication*
    
    </td>
    <td valign="top">
    
    Choose the authentication type of your communication system.

    > ### Note:  
    > `NO_AUTH` **is not** supported.


    
    </td>
    </tr>
    </table>
    



<a name="loio4916c1ea4a654ee9baf076f0d4e7cb52__result_jlm_sfb_5qb"/>

## Results

You have now created a destination for your external system.



## Next Steps

If you've switched from user/password-based authentication to certificate-based authentication and you've confirmed that the certificate-based communication works, it's recommended that you remove the password authentication from the technical communication user. This ensures a clean authentication setup.

**Parent topic:**[External Systems](external-systems-9ca3083.md "Connect to your external financial system to retrieve information about organizational units, the factory calendar, and so on.")

**Next:**[How to Set Up Certificate-Based Authentication](how-to-set-up-certificate-based-authentication-105dd8f.md "Create a destination certificate in the SAP BTP cockpit to enable certificate-based authentication for the connection between SAP Advanced Financial Closing and your external communication system.")

**Previous:**[How to Connect to a External System as a Communication System](how-to-connect-to-a-external-system-as-a-communication-system-ea13039.md "Connect to your external system to retrieve information about organizational units, the factory calendar, and so on.")

