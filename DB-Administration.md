## Recipes for Specific Tasks:

* Add a user to the database *(see this [[StackOverflow answer|https://stackoverflow.com/questions/19094970/how-do-i-create-a-new-user-in-a-sql-azure-database]])*:

  As of Azure SQL 12, users can be created directly in the target database without modifying `master`:
  ```
  CREATE USER [MyUser] WITH PASSWORD = 'Secret';
  ALTER ROLE [db_datareader] ADD MEMBER [MyUser]; -- or sp_addrolemember
  ```