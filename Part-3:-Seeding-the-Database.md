Q1. What class handles seeding the database?

A. Configuration.cs under the Migrations folder.

Q2. What method do you use to add initial data?

A. The Seed method in Configuration.cs will fill the database with initial data.

Q3. How do you make sure you don’t add the data twice?

A. By using a "context.Authors.AddOrUpdate()" method, you can make sure that the database is either updating existing data, or adding new data.