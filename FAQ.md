1. How much downtime will the application experience?

    The migration script uses RDS renaming to transition from the old RDS to the new RDS so the downtime is only    limited to how long this renaming process takes which is around 2 minutes.

2. Are views supported?

    No. MySQL views will not be migrated. This will have to be migrated manually using the following [[procedure|views_migration]].
