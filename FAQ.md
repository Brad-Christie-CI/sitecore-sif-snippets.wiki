# Frequently Asked Questions

Errors listed below just to be indexed/referenced. Try CTRL+F and see if your's exists.

### Azure / sp_configure

> The command started with the following: "exec sp_configure 'contained database authenticati" Could not find stored procedure 'sp_configure'. Install-SitecoreConfiguration : Command C:\Program Files\iis\Microsoft Web Deploy V3\msdeploy.exe returned a non-zero exit code - (-1)

SQL Azure [does not support](https://docs.microsoft.com/en-us/azure/sql-database/sql-database-transact-sql-information). You'll need to use [`ALTER DATABASE SCOPE CONFIGURATION`](https://msdn.microsoft.com/library/mt629158.aspx) instead.