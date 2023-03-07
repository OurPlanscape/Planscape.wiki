There are two main steps to pushing a new release to AWS: migrate the schema and use GitHub automation
to deploy to AWS.

## Migrate schema

Follow the instructions in [Migrate schema](#Migrate-schema) to migrate the database schema.

## Build and deploy a new release
From the [OurPlanscape/Planscape](https://github.com/OurPlanscape/Planscape) page, click the 
"Create a new release" link on the right side of the page.  This will take you to the release page.

1. Click "Choose a tag" and create a new tag.
1. Fill in the "Release title" section.
1. Click "Generate release notes" to fill in the description.
1. For test versions, click "Set as a pre-release".
1. Click "Publish release".

# Migrate schema

To update the Postgres database with new schema, follow these steps:
1. **IMPORTANT** Check the settings in your ```.env``` file of ```PLANSCAPE_DATABASE_HOST``` and 
```PLANSCAPE_DATABASE_PASSWORD``` to be sure you are updating the right database.

1. From the ```src/planscape``` directory, run the command
   ```
   python manage.py migrate
   ```
