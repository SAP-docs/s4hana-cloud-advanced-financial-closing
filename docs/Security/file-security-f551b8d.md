<!-- loiof551b8df53714338b0e869110e7ba51e -->

# File Security

Security measures taken with regard to uploaded files.

SAP Advanced Financial Closing runs malware scans asynchronously when users upload attachments to task list templates, task lists, and task group templates. After upload, the attachment is scanned in the background using the SAP Malware Scanning service. For more information, see [SAP Malware Scanning Service](https://help.sap.com/docs/malware-scanning-servce?version=Cloud) and [What Is SAP Malware Scanning Service?](https://help.sap.com/docs/malware-scanning-servce/sap-malware-scanning-service/what-is-sap-malware-scanning-service?version=Cloud).

Depending on the scan result, the attachment gets one of the following scan statuses:


<table>
<tr>
<th valign="top">

Scan Status

</th>
<th valign="top">

Download Available

</th>
<th valign="top">

Details

</th>
</tr>
<tr>
<td valign="top">

*Pending*

</td>
<td valign="top">

No

</td>
<td valign="top">

The scan is still in progress.

</td>
</tr>
<tr>
<td valign="top">

*Clean*

</td>
<td valign="top">

Yes

</td>
<td valign="top">

No malware was found.

</td>
</tr>
<tr>
<td valign="top">

*Infected*

</td>
<td valign="top">

No

</td>
<td valign="top">

Malware was detected.

The attachment file is deleted automatically, but the entry remains visible until the user who uploaded it deletes it.

An email notification is sent to the user who uploaded the attachment, regardless of any email notification scenarios. Only the user who uploaded the attachment is notified.

</td>
</tr>
</table>

Files uploaded for user management are scanned synchronously and upload is rejected if malware is detected.



## Result Files from External Systems

SAP Advanced Financial Closing integrates with external systems, such as BlackLine, as described under [Integration Capabilities](../Integration-Capabilities/integration-capabilities-8aa10e1.md). When you use an integration with an external system, the external system reports results back to SAP Advanced Financial Closing. The result attachments from these external systems are **referenced** by SAP Advanced Financial Closing, but they are not stored in SAP Advanced Financial Closing. As a result, SAP Advanced Financial Closing **does not run its malware scan** on these attachments.

> ### Caution:  
> The external system always owns the data and should run the malware scan.

If you upload attachments for tasks from external systems directly in SAP Advanced Financial Closing, SAP Advanced Financial Closing runs its usual malware scan.

