For database administrators and engineers, migrating a database can be a major headache. It’s such a headache that it actually prohibits some teams from migrating to AWS’ Relational Database Service (RDS), even though doing so would save them time and money in the long run.

Imagine you’re a DBA for Small Business Y and you want to manage your data in RDS, but you have three terabytes of data with a ton of tables, foreign keys and many dependencies. Back in the day, migrating your SQL Server database to RDS might have looked something like this:

    
    1.Dump all the existing data into a backup.
    2.Restore the data on an intermediary EC2 SQL Server instance.
    3.Connect to the new RDS instance.
    4.Generate metadata script from the source or intermediary instance.
    5.Execute metadata script on target RDS instance.
    6.Migrate the data to the RDS instance using SQL Server’s Import tool.
    7.Optional: Encounter complications such as import failures, loss of metadata integrity, loss of data, and extremely slow import speeds.
    

Enter AWS Database Migration Service. This new tool from AWS allows DBAs to complete migrations to RDS, or even to a database instance on EC2, with minimal steps and minimal downtime to the source database. What does that mean for you? No 2AM migrations and no tears.

Migrations with AWS DMS have three simple steps:

    1.Provision a replication instance
    2.Define source and target endpoints
    3.Create one or more tasks to migrate data between source and target

The service automates table-by-table migration into your target database without having to use any backups, dump files, or manually administering an intermediary database server. In addition, you can use the service to continue replicating changes from the source environment until you are ready to cutover. That means your application’s downtime will be just a few minutes instead of several hours or even days.

Another great feature of DMS is that you can watch the progress of each table’s migration in the AWS console. The dashboard allows users to see, in real time, how the migration is going and see exactly where any breakages occur.

