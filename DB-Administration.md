## Recipes for Specific Tasks:

* Add a user to the database *(see this [[StackOverflow answer|https://stackoverflow.com/questions/19094970/how-do-i-create-a-new-user-in-a-sql-azure-database]])*:

  As of Azure SQL 12, users can be created directly in the target database without modifying `master`:
  ```
  CREATE USER [MyUser] WITH PASSWORD = 'Secret';
  ALTER ROLE [db_datareader] ADD MEMBER [MyUser]; -- or sp_addrolemember
  ```

* Update user password. Connect to DB as master user (user from SQL server instance, not SQL database). This can be done in the Azure Portal, Query Editor:

  Do not need to connect to `master` database, if user was created directly in the target database as described above:
  ```
  ALTER USER [MyUser] WITH PASSWORD = 'Updated' OLD_PASSWORD='Secret';
  ```