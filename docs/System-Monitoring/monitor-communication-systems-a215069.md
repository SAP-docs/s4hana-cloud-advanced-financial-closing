<!-- loioa215069e4c534617acde3e03393b3168 -->

# Monitor Communication Systems

You use the app to check the status of your connected communication systems and tackle any issues. *Monitor Communication Systems* 



To perform your financial close, you have connected one or more financial communication systems as described in the previous topics. For your financial close to work, the connection to the systems has to work and synchronization of data has to be successful. To get an overview of the current statuses of your systems, you can use the app. The app shows you an overall status for each system and provides detailed information about the source of any issues. *Monitor Communication Systems* 



-   Overview of overall system statuses

-   Source of any errors

-   Detailed information about checks and synchronization runs

-   Option to start new checks or synchronization runs manually

-   Detailed error messages for specific checks and synchronization runs




<a name="loioa215069e4c534617acde3e03393b3168__section_yzc_lwt_ytb"/>

## Key Features



<a name="loioa215069e4c534617acde3e03393b3168__section_zgv_l2p_g5b"/>

## Statuses



### Overall System Status

The following system statuses are possible:

**Overall System Status**


<table>
<tr>
<th valign="top">

System Status

</th>
<th valign="top">

Description

</th>
</tr>
<tr>
<td valign="top">

*OK*

</td>
<td valign="top">

No connection or synchronization issues were detected. No further action required.

</td>
</tr>
<tr>
<td valign="top">

*Warning*

</td>
<td valign="top">

Warnings for this system exist. Check the *Status Source* column and the system details for more information.

</td>
</tr>
<tr>
<td valign="top">

*Error*

</td>
<td valign="top">

One or more issues were detected. Check the *Status Source* column and the system details for more information. Tackle any issues and restart the check or synchronization run affected.

</td>
</tr>
</table>



### Connection Status

The connection status is checked regularly. However, the frequency depends on the status that was set during the last check. The status is checked as follows:

**Connection Status Checks**


<table>
<tr>
<th valign="top">

Status During Last Check

</th>
<th valign="top">

Time Period After Status Was Set

</th>
<th valign="top">

Check Frequency

</th>
</tr>
<tr>
<td valign="top">

*OK*

</td>
<td valign="top">

Always

</td>
<td valign="top">

Every three hours

</td>
</tr>
<tr>
<td valign="top" rowspan="3">

*Error*

</td>
<td valign="top">

First 24 hours

</td>
<td valign="top">

Every 15 minutes

</td>
</tr>
<tr>
<td valign="top">

Days 1 to 30

</td>
<td valign="top">

Decreasing frequency between every hour and every 12 hours

</td>
</tr>
<tr>
<td valign="top">

After 30 Days

</td>
<td valign="top">

Every 24 hours

</td>
</tr>
</table>

> ### Note:  
> Connection issues can also be detected outside any scheduled checks, for example, when a user tries to schedule a task in the corresponding communication system. If an issue is detected this way, but the connection status is *OK* based on the last connection check, an additional connection check is scheduled to happen within the next 15 minutes. You can then find the results in the *Monitor Communication Systems* app.
> 
> The following graphic illustrates this process \(click on the title to expand the graphic\):
> 
>   
>   
> **Additional Connection Check**
> 
> ![Graphic depicting the process leading to an additional connection check: First, a regular check is successful and set the connection status to OK. Then, a user tries to schedule a job in the same communication system. The scheduling fails due to connection issues. Accordingly, an additional connection check is planned to start within the next 15 minutes. If this check is successful, the connection status stays in status OK. If the check fails, the connection status for this system is set to Error.](images/Image_Extraordinary_Connection_Check_f12b958.png "Additional Connection Check")

> ### Note:  
> If the connection check doesn't show any successful result for three hours, the following processes are deactivated until the connection check is successful again:
> 
> -   Synchronization of master data
> 
> -   Scheduling of *Job* tasks
> 
> 
> In this case, the *Synchronization* tile and the *Scheduling* tile show status *Paused*.



### Synchronization Status

The synchronization check follows the frequency and rules as described under [Synchronization of Communication Systems](../Connectivity/synchronization-of-communication-systems-a86348d.md).



### Authentication Status

For systems that use certificate-based authentication, the authentication status provides more information about the certificate used for authentication between and the communication system. The status indicates whether everything is OK or whether the certificate is near expiration \(that is, it expires within the next 30 days\) or already expired. If the certificate expires without being renewed, the connection between the communication system and is disrupted. SAP Advanced Financial Closing SAP Advanced Financial Closing 



### Scheduling Queue

The scheduling queue information reflects the status of the scheduling queue of a communication system and provides an overview of the tasks for which the scheduling is in preparation. It also shows how many of those are overdue. A task scheduling is considered overdue under the following conditions:

-   **Task that is scheduled to start immediately:** Task is considered overdue **immediately** if scheduling doesn't happen.

-   **Task that is scheduled for a specific point in time:** Task is considered overdue if it still hasn't been scheduled **15 minutes before** the scheduled start.


> ### Remember:  
> If the connection check doesn't show any successful result for three hours, the following processes are deactivated until the connection check is successful again:
> 
> -   Synchronization of master data
> 
> -   Scheduling of *Job* tasks



### Task Model Management Status

For systems that can allow task model management from within , the task model management status indicates whether any issues exist. SAP Advanced Financial Closing 

-   **[How to Check the System Information](how-to-check-the-system-information-1f3c6dd.md "Check that the system information available is correct.")**  
Check that the system information available is correct.
-   **[How to Check the Overall System Status](how-to-check-the-overall-system-status-f30be05.md "Check the overall statuses of your connected communication systems.")**  
Check the overall statuses of your connected communication systems.
-   **[How to Tackle Connection Issues](how-to-tackle-connection-issues-7b0898e.md "Check the connection status of your communication system and tackle any existing
		issues.")**  
Check the connection status of your communication system and tackle any existing issues.
-   **[How to Tackle Synchronization Issues](how-to-tackle-synchronization-issues-ed8c4ec.md "Check the synchronization status of your communication system and tackle any issues.")**  
Check the synchronization status of your communication system and tackle any issues.
-   **[How to Tackle Authentication Issues](how-to-tackle-authentication-issues-e2958d9.md "Check the status of the certificate-based authentication and tackle any existing
		issues.")**  
Check the status of the certificate-based authentication and tackle any existing issues.
-   **[How to Tackle Scheduling Issues](how-to-tackle-scheduling-issues-3f7687a.md "Check the scheduling status of your communication system and tackle any existing issues.")**  
Check the scheduling status of your communication system and tackle any existing issues.
-   **[How to Tackle Task Model Management Issues](how-to-tackle-task-model-management-issues-18301a9.md "Check the status of the task model management and tackle any existing
		issues.")**  
Check the status of the task model management and tackle any existing issues.
-   **[Notifications About Communication System Errors and Statuses](notifications-about-communication-system-errors-and-statuses-8bf4cd3.md "Get an overview of notifications about communication system errors.")**  
Get an overview of notifications about communication system errors.

