## Migration rules
We want to achieve [zero downtime deployments](https://github.com/elafarge/blog-articles/blob/master/01-no-downtime-migrations/zero-downtime-database-migrations.md), so we:
- Don't rename columns, add a new one, deprecate the old one, remove it in a refactoring PR later
- Don't drop tables or remove columns, mark them as deprecated and then remove in refactoring PR
- Try to copy over user data into new tables/ columns/ as they are created (unless it's not structurally possible)
- Allow users to "refresh" their inventories to the newest schema, so things like data queried during onboarding can be added to inventories created before this was done

Deprecation in TypeScript works e.g. like this:
```ts
  /** @deprecated moved to ActivityValue */
  activityValue?: number | null; // TODO remove
```
Can be done for functions or classes as well. Should show up in IDE docs.

## Writing a migration
Follow these steps when you want to change the CityCatalyst backend database structure:

1. Run `npm run db:gen-migration my_migration_name` (replacing the last param with a name that reflects what the migration is doing and to which table).
1. Rename the created file from .js to .cjs (because our code base is mainly TypeScript and uses ES Modules by default, but Sequelize expects CommonJS).
1. Edit the migration code (making sure to create a transaction if you have multiple statements/ queries in it). Make sure to also add logic to the `down` function that reverses the changes made in `up` (usually in the opposite order, but not always necessary).
1. Run `npm run db:migrate` to execute your migration and update your local database.
1. Edit the TypeScript model(s) for the table(s) you've changed. Usually you need to add new columns in ~4 places in it. Don't forget to remap `snake_case` column names to the `camelCase` name used in TypeScript (rest of API) in the fields definitions at the bottom of the model file.
    - Alternatively, you can re-run the model generator script just for this model. This will re-create the model file based on your current database schema. The script is in `app/scripts/sequelize-auto.sh` and you need to pass `MyTableName MyOtherTableName` to it in order to only run for certain DB tables.  
      - Documentation for sequelize auto is here: https://github.com/sequelize/sequelize-auto
      - Make sure to only commit relevant changes here as a bunch of these model files (and `init-models.ts`) were manually edited after generating them.
1. If you created/ changed relations between tables and didn't use sequelize-auto to update the models, don't forget to add the relevant relations to `app/src/models/init-models.ts` as well.
1. Commit and push your changes to a PR.
1. When the PR gets merged, your migrations are executed on the dev environment. If the data there is inconsistent with your migrations, you will get a deployment error which can be resolved by adjusting the migration and merging/ pushing to develop again.
1. Migrations can NOT be edited after they were successfully merged and run, only during the PR process. If you need to adjust a table again, create a new migration that performs the new changes.