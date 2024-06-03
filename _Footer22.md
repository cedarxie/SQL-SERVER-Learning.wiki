<html>
<body>
<!--StartFragment--><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Database Mail, as you would expect from its name, is a solution for sending e-mail messages from the SQL Server Database Engine to users. Using Database Mail, database applications can send e-mail messages that can, for example, contain query results or simply alert a user about an event that occurred in the database.</p><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The process of Database Mail configuration has three main steps. In order to complete this successfully, we need to:</p><ul style="box-sizing: border-box; margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; list-style: outside disc; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="margin: 0px 0px 0px 2.57143rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline;">create a Database Mail account,</li><li style="margin: 0px 0px 0px 2.57143rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline;">create a Database Mail profile,</li><li style="margin: 0px 0px 0px 2.57143rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline;">and configure those two to work together</li></ul><span id="more-23788" style="margin: 0px; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></span><span style="color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><h2 style="margin: 1.71429rem 0px; padding: 0px; border: 0px; font-size: 27px; vertical-align: baseline; clear: both; line-height: 1.6; color: rgb(51, 122, 183); font-weight: normal; font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Configuring Database Mail</h2><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">To create a Database Mail profile, we can use either the Database Mail Configuration Wizard or T-SQL code. Using Configuration Wizard is easier, but bear in mind that Database Mail is turned off in<span> </span><a href="https://en.wikipedia.org/wiki/SQL_Server_Express" target="_blank" rel="nofollow noopener noreferrer" style="margin: 0px; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; outline: none; color: rgb(96, 106, 219); text-decoration: none;">SQL Server Express</a><span> </span>editions.</p><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Usually, all we need to do is go in Object Explorer, connect to the SQL Server instance we want to configure Database Mail on and expand the server tree. Then expand the Management node and double-click Database Mail or right-click and choose<span> </span><strong style="margin: 0px; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline;">Configure Database Mail</strong><span> </span>to open the Database Mail Configuration Wizard:</p><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><img decoding="async" src="https://www.sqlshack.com/wp-content/uploads/2017/11/word-image-107.png" alt="Configure Database Mail option from the right-click context menu in Object Explorer" style="margin: 0px auto; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; max-width: 100%; opacity: 0.95; display: block;"></p><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Since<span> </span><a href="https://www.microsoft.com/en-us/download/details.aspx?id=54284" target="_blank" rel="nofollow noopener noreferrer" style="margin: 0px; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; outline: none; color: rgb(96, 106, 219); text-decoration: none;">Microsoft SQL Server 2016 Express</a><span> </span>edition is used in this article as an example, the Management node does not have Database Mail:</p><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><img decoding="async" src="https://www.sqlshack.com/wp-content/uploads/2017/11/word-image-108.png" alt="Management node from Object Explorer in Microsoft SQL Server 2016 Express version" style="margin: 0px auto; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; max-width: 100%; opacity: 0.95; display: block;"></p><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This doesn’t mean we cannot use it because it’s only not available as an interface, but it’s still available in the SQL Server Database Engine itself. We just need to enable it using T-SQL.</p><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">To enable Database Mail, run the following code:</p><div id="urvanov-syntax-highlighter-665e4afe007bd626456392" class="urvanov-syntax-highlighter-syntax crayon-theme-ssms2012 urvanov-syntax-highlighter-font-courier-new urvanov-syntax-highlighter-os-pc print-yes notranslate urvanov-syntax-highlighter-wrapped" data-settings=" no-popup minimize scroll-always disable-anim wrap" style="margin: 12px 0px; padding: 0px; border-width: 1px !important; border-style: solid !important; border-color: rgb(153, 153, 153) !important; border-image: initial; font-size: 12px !important; vertical-align: baseline; text-shadow: none !important; background: rgb(255, 255, 255) !important; text-align: left; box-sizing: border-box; text-size-adjust: none; overflow: hidden !important; position: relative !important; direction: ltr !important; width: 696.669px; font-family: Monaco, MonacoRegular, &quot;Courier New&quot;, monospace; font-weight: 500; color: rgb(37, 37, 37); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; line-height: 15px !important; height: auto;"><div class="urvanov-syntax-highlighter-plain-wrap" style="margin: 0px !important; padding: 0px !important; border: 0px; font-size: 12px; vertical-align: baseline; font-family: &quot;Courier New&quot;, monospace !important; background: 0px center; text-align: left; height: auto !important;"></div><div class="urvanov-syntax-highlighter-main" style="margin: 0px; padding: 0px; border: 0px; font-size: 12px; vertical-align: baseline; font-family: &quot;Courier New&quot;, monospace !important; background: 0px center; text-align: left; width: 695.069px; overflow: auto; position: relative; z-index: 1;">
123456 | sp_configure 'Database Mail XPs', 1;GORECONFIGUREGO
-- | --


</div></div><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This SELECT statement returns a list of products with a specific condition in mind:</p><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><img decoding="async" src="https://www.sqlshack.com/wp-content/uploads/2017/11/word-image-139.png" alt="Script for sending an email using the sp_send_dbmail stored procedure with results from a query" style="margin: 0px auto; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; max-width: 100%; opacity: 0.95; display: block;"></p><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">But more importantly, it sends an e-mail with results of that Select statement as an attachment to the e-mail recipients:</p><p style="margin: 0px 0px 1.71429rem; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; line-height: 1.71429; color: rgb(37, 37, 37); font-family: &quot;Segoe UI&quot;, Tahoma, Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><img decoding="async" src="https://www.sqlshack.com/wp-content/uploads/2017/11/word-image-140.png" alt="Gmail inbox showing an e-mail with results of a SELECT statement as an attachment" style="margin: 0px auto; padding: 0px; border: 0px; font-size: 14px; vertical-align: baseline; max-width: 100%; opacity: 0.95; display: block;"></p><!--EndFragment-->
</body>
</html>Database Mail, as you would expect from its name, is a solution for sending e-mail messages from the SQL Server Database Engine to users. Using Database Mail, database applications can send e-mail messages that can, for example, contain query results or simply alert a user about an event that occurred in the database.

The process of Database Mail configuration has three main steps. In order to complete this successfully, we need to:

create a Database Mail account,
create a Database Mail profile,
and configure those two to work together
Configuring Database Mail
To create a Database Mail profile, we can use either the Database Mail Configuration Wizard or T-SQL code. Using Configuration Wizard is easier, but bear in mind that Database Mail is turned off in [SQL Server Express](https://en.wikipedia.org/wiki/SQL_Server_Express) editions.

Usually, all we need to do is go in Object Explorer, connect to the SQL Server instance we want to configure Database Mail on and expand the server tree. Then expand the Management node and double-click Database Mail or right-click and choose Configure Database Mail to open the Database Mail Configuration Wizard:

Configure Database Mail option from the right-click context menu in Object Explorer
Since [Microsoft SQL Server 2016 Express](https://www.microsoft.com/en-us/download/details.aspx?id=54284) edition is used in this article as an example, the Management node does not have Database Mail:

Management node from Object Explorer in Microsoft SQL Server 2016 Express version
This doesn’t mean we cannot use it because it’s only not available as an interface, but it’s still available in the SQL Server Database Engine itself. We just need to enable it using T-SQL.

To enable Database Mail, run the following code:

 
'''sp_configure 'Database Mail XPs', 1;
GO
RECONFIGURE
GO'''
 
In this case, running the code triggered an error:

Msg 15123, Level 16, State 1, Procedure sp_configure, Line 62 [Batch Start Line 0]
The configuration option ‘Database Mail XPs’ does not exist, or it may be an advanced option.

Failed executed script for changing show advanced options default value from 0 to 1
This is going to happen from time to time because this is an advanced option. To fix this, we need to change the show advanced options default value from 0 to 1.

To do this run the following code:

sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
GO
 
sp_configure 'Database Mail XPs', 1;
GO
RECONFIGURE
GO
This time, the query is executed successfully. Once these two options are changed from ‘0’ to ‘1’, Database Mail is turned on:

Successfully executed script for changing show advanced options default value from 0 to 1
Now we can get back to setting up the e-mail profile and adding an e-mail account. To do this we will use some stored procedures in [msdb](https://docs.microsoft.com/en-us/sql/relational-databases/databases/msdb-database) database.

To create a new Database Mail profile named ‘Notifications’ we will use the [sysmail_add_profile_sp](https://docs.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sysmail-add-profile-sp-transact-sql) stored procedure and the following code:

-- Create a Database Mail profile  
EXECUTE msdb.dbo.sysmail_add_profile_sp  
    @profile_name = 'Notifications',  
    @description = 'Profile used for sending outgoing notifications using Gmail.' ;  
GO
To grant permission for a database user or role to use this Database Mail profile, we will use the [sysmail_add_principalprofile_sp](https://docs.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sysmail-add-principalprofile-sp-transact-sql) stored procedure and the following code:

-- Grant access to the profile to the DBMailUsers role  
EXECUTE msdb.dbo.sysmail_add_principalprofile_sp  
    @profile_name = 'Notifications',  
    @principal_name = 'public',  
    @is_default = 1 ;
GO
To create a new Database Mail account holding information about an SMTP account, we will use the [sysmail_add_account_sp](https://docs.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sysmail-add-account-sp-transact-sql) stored procedure and the following code:

-- Create a Database Mail account  
EXECUTE msdb.dbo.sysmail_add_account_sp  
    @account_name = 'Gmail',  
    @description = 'Mail account for sending outgoing notifications.',  
    @email_address = 'Use a valid e-mail address',  
    @display_name = 'Automated Mailer',  
    @mailserver_name = 'smtp.gmail.com',
    @port = 465,
    @enable_ssl = 1,
    @username = 'Use a valid e-mail address',
    @password = 'Use the password for the e-mail account above' ;  
GO
To add the Database Mail account to the Database Mail profile, we will use the [sysmail_add_profileaccount_sp](https://docs.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sysmail-add-profileaccount-sp-transact-sql) stored procedure and the following code:

-- Add the account to the profile  
EXECUTE msdb.dbo.sysmail_add_profileaccount_sp  
    @profile_name = 'Notifications',  
    @account_name = 'Gmail',  
    @sequence_number =1 ;  
GO
Execute the code from all stored procedures, and you should get the message that the whole code is executed successfully:

Successfully executed script for configuring SQL Server send email function
If for some reason, execution of the code above returns an error, use the following code to roll back the changes:

EXECUTE msdb.dbo.sysmail_delete_profileaccount_sp @profile_name = 'Notifications'
EXECUTE msdb.dbo.sysmail_delete_principalprofile_sp @profile_name = 'Notifications'
EXECUTE msdb.dbo.sysmail_delete_account_sp @account_name = 'Gmail'
EXECUTE msdb.dbo.sysmail_delete_profile_sp @profile_name = 'Notifications'
If anything goes wrong, executing the stored procedures individually could help in troubleshooting the issue. Just make sure to execute the ‘sysmail_add_profileaccount_sp’ stored procedure after the Database Account, and a Database Profile are created.

Test Database Mail configuration
Okay, now we’ve set up an email account, so what’s next? Well, let’s send a test e-mail and see if it works.

As we mentioned before, we could send an e-mail to alert a user about an event that occurred in the database and this is exactly what we are going to do later on using a simple DML trigger. For now, let’s just send an e-mail to the specified recipient using the [sp_send_dbmail](https://docs.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-send-dbmail-transact-sql) stored procedure.

EXEC msdb.dbo.sp_send_dbmail
     @profile_name = 'Notifications',
     @recipients = 'Use a valid e-mail address',
     @body = 'The database mail configuration was completed successfully.',
     @subject = 'Automated Success Message';
GO
The Results grid will show the message that the e-mail is queued and ID number:

Script for sending an email message using the sp_send_dbmail stored procedure
The code above should send an e-mail using the profile that was previously created to a recipient specified @recipients argument. The subject and body are specified @body and @subject arguments.

Pretty simple, right? Well, not exactly. In this case and in most situations in the real world the mail will not be sent successfully even though every step during the configuration was successful.

Troubleshooting Database Mail
In this case, the e-mail message was successfully queued, but the message was not delivered.

First things first, check if Database Mail is enabled by executing the following code:

sp_configure 'show advanced', 1; 
GO
RECONFIGURE;
GO
sp_configure;
GO
In the Results grid, make sure that the ‘run_value’ column for Database Mail XPs is set to 1:

Script for checking whether SQL Server Database Mail is enabled or not
To send e-mails, the user must also be a member of the DatabaseMailUserRole server role. Members of the sysadmin fixed server role and msdb db_owner role are members automatically. This can be easily checked by going to Security > Logins, right-click the current user and select Properties. In the Login Properties dialog click the ‘Server Roles’ page and make sure that the ‘sysadmin’ server role is checked:

User Login Properties settings for adding sysadmin server role privileges to a user
The Database Mail system logs e-mail activity in the ‘msdb’ database. To view the error messages returned by Database Mail, execute the following code:

 
SELECT * FROM msdb.dbo.sysmail_event_log;
 
The statement will return logs and in a case like ours when e-mails are not delivered look for the errors under the ‘event_type’ column:

Results grid of SSMS populated with messages returned by the SQL Server Database Mail system

These logs have all sorts of useful information that could help in troubleshooting, and we are in particular interested in the ‘description’ column as it holds detailed information about the error and what went wrong.

The very first error logged says:

2 error 2017-11-13 00:18:27.800 The mail could not be sent to the recipients because of the mail server failure. (Sending Mail using Account 5 (2017-11-13T00:18:27). Exception Message: Cannot send mails to mail server. (The SMTP server requires a secure connection or the client was not authenticated. The server response was: 5.5.1 Authentication Required. Learn more at). ) 12092 1 NULL 2017-11-13 00:18:27.800 sa

However, this information won’t be useful unless there is some documentation e.g. in the TechNet library. There is an article about [Troubleshooting Database Mail](https://technet.microsoft.com/en-us/library/ms188663(v=sql.105).aspx) that provides information for users to quickly isolate and correct common problems with Database Mail, but going through the documentation was not helpful in this case and it took a long time without success.

One other message that was logged of this type was:

28 error 2017-11-14 16:20:01.107 The mail could not be sent to the recipients because of the mail server failure. (Sending Mail using Account 6 (2017-11-14T16:20:01). Exception Message: Cannot send mails to mail server. (Failure sending mail.). ) 14452 8 NULL 2017-11-14 16:20:01.107 sa

The problem, in general, is not with the Database Mail itself and its functionality. The error description messages are not predefined in the SQL Server Engine. This explains the missing Microsoft documentation. Those messages are usually authentication responses from SMTP servers that are required before allowing access to mail services.

To troubleshoot this further, we need to approach the problem from another perspective.

So far in troubleshooting, we have verified the following general steps:

Database Mail is enabled
The user is properly configured to send Database Mail
Sending a test e-mail doesn’t work
No TechNet library documentation could be found for the error messages logged
Another approach could be to setup an e-mail account used for sending outgoing notifications on another e-mail client like [Microsoft Outlook](https://products.office.com/en-us/outlook/email-and-calendar-software-microsoft-outlook). This should be fairly simple as both Gmail and MS Outlook are well-known services that should work together and there’s online documentation available on official websites.

To use the Gmail account with MS Outlook, we have to configure it to work with [POP3](https://en.wikipedia.org/wiki/Post_Office_Protocol) or [IMAP](https://en.wikipedia.org/wiki/Internet_Message_Access_Protocol).

Log onto your Gmail account at [www.gmail.com](https://mail.google.com/) and click the Settings in the top right corner:

Right-click context menu for opening SQL Server Database Mail Gmail settings
Choose the Forwarding and POP/IMAP tab at the top of the page:

Forwarding and POP/IMAP tab of Gmail settings

In the IMAP Access section, make sure that Enable IMAP option is selected and click the [Configuration instructions](https://support.google.com/mail/answer/75726?hl=en) link at the bottom:

IMAP Access section for enabling IMAP option and other email configuration instructions

This will open an instruction webpage on how to set up IMAP. Skip the 1st step as we already checked and verified that IMAP is turned on.

Fire up Outlook client to add the Gmail email account to it. Once Outlook is opened, click the File tab, and select Add Account:

An option to add account in Outlook client under the File tab
In the Add Account dialog, select the Manual setup or additional server types option and click the Next button:

Add Account dialog in Outlook client with Manual setup or additional server types option checked
In the next step, choose the POP or IMAP option and click the Next button:

Add Account dialog in Outlook client with POP or IMAP option checked
Use the information from the table below to set up Outlook client with the correct settings:

Incoming Mail (IMAP) Server	imap.gmail.com
Requires SSL: Yes
Port: 993
Outgoing Mail (SMTP) Server	smtp.gmail.com
Requires SSL: Yes
Requires TLS: Yes (if available)
Requires Authentication: Yes
Port for SSL: 465
Port for TLS/STARTTLS: 587
Under User Information section, make sure to enter a valid e-mail address. The e-mail address entered here will be automatically set as User Name for the Logon Information once the Account Type is selected from the drop-down box. Once finished, click the More Settings button on the right to configure additional settings before continuing further:

Add Account dialog in Outlook client with the email server settings for an account
This will open the Internet e-mail settings dialog. Leave everything as it is under the General tab. Next, click the Outgoing Server tab, check the My outgoing server (SMTP) requires authentication check-box and select the Use same settings as my incoming mail server option:

Internet Email Settings dialog in Windows with Use same settings as my incoming mail server option checked
Move on to the Advanced tab. Once again, use the information from the table above to set server port numbers. Set the incoming server (IMAP) to 993, and the outgoing server (SMTP) to 465. From the drop-down boxes select the SSL/TLS type of encrypted connection for both IMAP and SMTP servers. Leave the rest as it is and click the OK button to confirm settings:

Internet Email Settings dialog in Windows with server port numbers configured
Now it’s the time to test e-mail account settings to ensure that the entries are correct. Click the Next button and this will pop-up two additional dialogs. In the first dialog, Outlook will perform two tasks:

Log onto incoming mail server (IMAP)
Send test e-mail message
This step is crucial as this task previously failed for Database Mail. In the second dialog, Outlook will ask for the username and password. This was already configured, optionally check the Save this password in your password lint option if your Windows user account is password-protected, and no other person has access to it:

Internet Email dialog in Windows for configuring user name and password for an IMAP server 
Note: The credential dialog can pop-up more than one time. Just click the OK button each time, until the server stops asking for login information. This usually happens when something is not configured right e.g. username or password, port numbers, etc.

In this case, the first task failed and sending test e-mail message failed as well right afterward:

Test Account Settings dialog in Windows showing a failed log onto the IMAP mail server
Some applications and devices use less secure sign-in technology, which makes their respective accounts more vulnerable and Gmail will block these sign-in requests. By default, access for these applications is turned off, but we can also turn access on to use them despite the risks. In this case, we also have to.

This can be solved by logging into Gmail account and making sure that [Less secure apps](https://support.google.com/a/answer/6260879?hl=en) option is enabled for the desired account. Go to the [Less secure apps](https://myaccount.google.com/lesssecureapps) section of the Gmail account and enable access for less secure applications.

Note: This setting is not available for accounts with [2-Step Verification](https://www.google.com/landing/2step/) enabled. Such accounts require an application-specific password for less secure apps access.

Since this account has 2-Step Verification enabled, we have to turn it off, so we can continue further.

Go to ’Sign in & security’ section of [My Account](https://myaccount.google.com/), select 2-Step Verification, sign in using your credentials, and enter verification code if asked received via text message with a 6-digit verification code or phone call, and click the Turn off button:

Gmail 2-Step Verification option to enable/disable less secure apps access
A pop-up dialog will appear informing the user about security and vulnerability. We are aware of this, so just click the Turn off button to continue:

Confirmation dialog to disable Gmail 2-Step Verification for less secure apps access
Now we can go back to the [Less secure apps](https://myaccount.google.com/lesssecureapps) section and allow access for less secure applications:

An option to allow less secure apps for the Gmail account enabled
Back to Outlook, click the Next button once again to test e-mail account settings and finally a message without errors. Both tasks completed successfully:

Test Account Settings dialog in Windows showing that all tests completed successfully
The test e-mail message is also delivered successfully which means that sending another test e-mail from Database Mail should work this time:

The inbox of Outlook client showing that an e-mail message is delivered successfully 

There is only one way to find out. Go back to SSMS and execute the code for sending the test e-mail:

EXEC msdb.dbo.sp_send_dbmail
     @profile_name = 'Notifications',
     @recipients = 'Use a valid e-mail address',
     @body = 'The database mail configuration was completed successfully.',
     @subject = 'Automated Success Message';
GO
Unfortunately, even after all this trouble, the test e-mail is not getting through. A quick look at the log files shows another error message of another type:

51 error 2017-11-18 16:21:22.803 The mail could not be sent to the recipients because of the mail server failure. (Sending Mail using Account 10 (2017-11-18T16:21:22). Exception Message: Cannot send mails to the mail server. (Failure sending mail.). ) 3564 14 NULL 2017-11-18 16:21:22.803 sa

At this point, let’s do a quick look up, just to make sure that the e-mail profile is configured the same as it is for Outlook. Execute the code from below:

SELECT [sysmail_server].[account_id],
       [sysmail_account].[name] AS [Account Name],
       [servertype],
       [servername] AS [SMTP Server Address],
       [Port]
FROM [msdb].[dbo].[sysmail_server]
     INNER JOIN [msdb].[dbo].[sysmail_account] ON [sysmail_server].[account_id] = [sysmail_account].[account_id];
This will return settings for account name, server type, server address, and port number:

An executed script in SSMS showing settings for account name, server type, server address, and port number of SQL Server Database Mail
Everything looks good, but the e-mail is still not getting out. A quick online lookup of the error message leads to a [Stack Overflow](https://stackoverflow.com/questions/33904527/sql-server-cannot-send-mails-to-mail-server-failure-sending-mail) thread in which the user has the exact same error message. In the comment section, another user says that changing the port number to 587 instead of 465, even though information from Gmail says otherwise, fixed the issue for him. As we are running out of options here, let’s try that and see what happens.

We will use the [sysmail_update_account_sp](https://docs.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sysmail-update-account-sp-transact-sql) stored procedure to change the port number in the existing Database Mail account.

Execute the following code:

EXECUTE msdb.dbo.sysmail_update_account_sp
        @account_name = 'Gmail',
        @port = 587;  
GO
Execute the code from the previous step to verify that the change is applied. The port number will change leaving all other account information intact:

Settings of the SQL Server send email service
For some reason configuration instructions for SSL provided by Google does not work on port 465 for Database Mail system, but port 587 that is specified for TLS/STARTTLS worked like a charm.

Finally, after giving it another try there is a new e-mail in the inbox sent from the Database Mail system:

The inbox of Gmail showing an e-mail with the body saying that dbmail was configured successfully
Send e-mail from a trigger
To demonstrate how to send an e-mail notification to a user when a specific event occurred in the database, we can create a simple trigger.

Use the code below to create a trigger named iProductNotification on the Product table which is contained in the Production schema:

USE AdventureWorks2014
GO
 
IF OBJECT_ID ('Production.iProductNotification', 'TR') IS NOT NULL
	DROP TRIGGER Purchasing.iProductNotification
GO
 
CREATE TRIGGER iProductNotification ON Production.Product
    FOR INSERT
AS 
    DECLARE @ProductInformation nvarchar(255);
    SELECT
	   @ProductInformation = 'A new product, ' + Name + ', is now available for $' + CAST(StandardCost AS nvarchar(20)) + '!'
	   FROM 
		  INSERTED i;
    EXEC msdb.dbo.sp_send_dbmail
	   @profile_name = 'Notifications',
	   @recipients = 'Use a valid e-mail address',
	   @body = @ProductInformation,
	   @subject = 'New product notification'
GO
This trigger will fire when an Insert statement is run against the Product table. The idea behind it is to collect basic information about a new product that is available like name and price and to wrap that information up in a simple e-mail message that will be sent to desired addresses using the Database Mail profile previously configured:

Script for creating a trigger and sending an email using the sp_send_dbmail stored procedure

Once the trigger is created, refresh the ‘Triggers’ node under the ‘Product’ table just to make sure that the trigger is created on the right table:

Triggers folder under a table in SQL Server Management Studio's Objects Explorer
Rather than typing the code for the Insert statement and because it’s easier, use the ‘Edit Top 200 Rows’ option from the right-click context menu on the table with the trigger. Fill in some information like working with Excel sheets. Once done, hit the Enter key to continue:

Adding a new product using the Edit Top 200 Rows option from Object Explorer
This will issue an Insert statement in the background and fire the trigger. As a result, the trigger will collect some information about the Insert statement, invoke the Database Mail profile, and use it send e-mail to the desired recipient:

The inbox of Gmail showing an e-mail with the body saying that a new product is available

Sending query results e-mail message
Another example could be sending an e-mail message that contains query results. Execute the following code:

EXEC msdb.dbo.sp_send_dbmail
     @profile_name = 'Notifications',
     @recipients = 'Use a valid e-mail address,
     @query =  'USE AdventureWorks2014;
			 GO
			 SELECT Name, ProductNumber, ListPrice AS Price
			 FROM Production.Product 
			 WHERE ProductLine = ''R''
			 AND DaysToManufacture < 4
			 ORDER BY Name ASC;
			 GO',
     @subject = 'Product list',
     @attach_query_result_as_file = 1;
This SELECT statement returns a list of products with a specific condition in mind:

Script for sending an email using the sp_send_dbmail stored procedure with results from a query
But more importantly, it sends an e-mail with results of that Select statement as an attachment to the e-mail recipients:

Gmail inbox showing an e-mail with results of a SELECT statement as an attachment