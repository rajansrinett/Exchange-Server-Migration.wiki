Exchange Server migration is a complex task that requires adequate planning and preparation to avoid downtime. In this post, we’ll be discussing the free manual method with stepwise instructions to migrate data from Exchange 2016 to Exchange 2019 Server. You need to first export the mailboxes from Exchange 2016 database to PSTs and then import the PSTs into the Exchange 2019 databases using Exchange Admin Center (EAC) or Exchange Management Shell (EMS). 
You may also use an Exchange EDB converter tool to directly migrate mailboxes from Exchange 2016 to Exchange 2019 Server in a few clicks. The software allows you to transfer mailboxes at much faster speed, thus helps minimize downtime. Unlike the manual method, the software doesn’t affect the server performance. 

However, you need to ensure that your current Active Directory, DNS, and organization are healthy before migrating from Exchange Server 2016 to Exchange Server 2019.

## How to Migrate Exchange 2016 to 2019 Safely?

First, set up an Exchange 2019 Server on a Windows Server 2019 machine and then set up the Service Connection Point (SCP), import certificates, and DNS records. For detailed steps, refer to [this guide](https://www.stellarinfo.com/article/exchange-2016-to-2019-migration.php). 

Then follow the steps discussed below to migrate mailboxes from Exchange 2016 to Exchange 2019 Server and complete the migration.

**Step 1: Assign Mailbox Import Export Role**

The Mailbox Import Export role is not assigned to any user by default, including the administrator. However, you can execute the following command in the EMS to check the users who have the Mailbox Import Export Permissions.

**Get-ManagementRoleAssignment –Role "Mailbox Import Export"**
 
If the role is not assigned to any user, execute the following PowerShell command in EMS to assign the Mailbox Import Export role to the desired user account, such as administrator.

**New-ManagementRoleAssignment –Role "Mailbox Import Export" –User "administrator"**

You can also use the EAC to assign or remove the [Mailbox Import Export role](https://www.stellarinfo.com/article/mailbox-import-export-role.php).

**Step 2: Create UNC Path on Source and Destination Server**

A UNC path is required to import or export mailboxes from the Exchange database. The exported PST files are saved in the UNC folder path location, which you can create in any directory. The steps are as follows: 

* Create a new folder at any desired location and then right-click on the folder. Choose Properties.
* Go to the Sharing tab and select Advanced Sharing….
* Check the ‘Share this folder’ option and then select Permissions.
* Click ‘Add…’ 
* Search and add ‘Exchange Trusted Subsystem’ and ‘Authenticated Users’ using the ‘Check Names’ button and then click ‘OK.’  
* Click ‘Authenticated Users’ and check the Change checkbox under ‘Allow.’ Do the same for ‘Exchange Trusted Subsystem’.
* Apply the changes and copy the UNC folder path location.
 
**Step 3: Export the Mailboxes from Exchange 2016 Database to PST**

To export mailboxes from Exchange 2016 Server for migration, follow these steps:

* Open Exchange Admin Center (EAC) and navigate to ‘recipients.’ 
* Click on the mailbox that you want to migrate to Exchange 2019 and click on the three dots … (more icon). 
* Select the ‘Export to a PST file’ option.  
* Select ‘Export only the contents of this mailbox’ and click ‘Next.’ 
* Paste the copied UNC folder path in the field and enter the mailbox name with the .pst extension. Click ‘Next.’ 
* Select the user who will receive an email once the mailbox is exported to PST successfully. Click ‘Finish.’ 
* Export all the mailboxes by repeating these steps and save the mailboxes to PST format at the UNC path.
 
You may also use the [New-MailboxExportRequest](https://www.stellarinfo.com/article/new-mailbox-export-request.php) Exchange Management Shell cmdlet to create a mailbox export request to export multiple mailboxes to PST at the UNC path.

**Step 4: Import PST into Exchange 2019 Database**

To import the mailboxes, you need to assign the Mailbox Import Export role (follow Step 1), create the UNC path on Exchange 2019 Server (Step 2), and copy all the mailboxes (PST) from Exchange 2016 UNC path. 

Then follow these steps:

* Open EAC on Exchange 2019 Server and click ‘recipients’. 
* Select or create a mailbox, if required, and click … (more option).
* Select Import PST. 
* Paste the UNC path on Exchange 2019 Server, where mailboxes are stored. You must enter the complete path with the .pst extension. For instance, \\IB-082\\PSTExport\\RaviSingh.pst. Then click Next > Next > Finish.
 
This will start importing the selected PST into the specified mailbox. You can check the progress from the notification and repeat the steps to import the mailboxes.

You may also use the New-MailboxImportRequest Exchange Management Shell cmdlet to create mailbox import requests and import multiple mailboxes. 

**Step 5: Decommission the Exchange 2016 Server**

Finally, after migrating the data from Exchange 2016 to Exchange 2019, you can go ahead and decommission the Exchange 2016 Server. After decommissioning, you can use the Control Panel or the following command to uninstall the Exchange Server 2016.

**Setup /mode:uninstall /IAcceptExchangeServerLicenseTerms**

Or simply shut down or delete the Server VM.

**To Wrap Up**

In this guide, we’ve discussed steps to migrate Exchange 2016 to Exchange 2019 with complete integrity and without any data loss. You can use the manual method discussed in this post to migrate mailboxes from Exchange 2016 Server to Exchange 2019. However, it requires additional roles, permissions, and technical expertise to import or export mailboxes from Exchange 2016 to Exchange 2019. However, using an [EDB converter tool](https://www.stellarinfo.com/email-repair/edb-pst-converter.php), such as Stellar Converter for EDB, you can directly export multiple mailboxes simultaneously at up to 4x speed from Exchange 2016 database (EDB) file to Exchange 2019. 
The software utilizes parallel processing technique and auto maps the source and destination mailboxes, making the migration faster and more convenient. You can also create new mailboxes directly from the software interface and don’t need additional permissions to import or export (migrate) the mailboxes.
