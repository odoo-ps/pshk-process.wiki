# Overview

In general, the purpose of upgrade/migration scripts are to adjust models/fields to a new environment, whether it is from Saas to SH, or upgrading Odoo version.

Since Odoo Model and Fields are fundamentally database tables and columns, upgrade/migration scripts are implicitly a database schema alteration

# Basic

One of the most basic task of migration that is often used by TC is data migration.

FCs often create studio fields that will at some point will be needed for development of a module. If the studio field already has a lot of data in it on the production database, instead of just creating new field, we should also migrate the data from the **studio field** to our **module field**.

For these simple data migration, we are going to create a server action with the following format:
![migration_1](https://github.com/odoo-ps/pshk-process/blob/master/img/migration/migration_1.png)

The script usually follows this format:

```sql
env.cr.execute("""			   
update model set new_field = x_studio_new_field;
""")
```
which will migrate the data of the studio field to the new field (row by row).

On top of data migration, to ensure consistency, we also di view migration. This is because often the studio fields will be put on view where user can edit. If we don't change the fields on the views that involve studio fields, the data input will still be done on studio field.

The script for view migration often follow this format:
```sql
env.cr.execute("""
update ir_ui_view set arch_db = replace(arch_db, 'x_studio_field', 'new_field') where arch_db like '%x_studio_field%';
""")
```
which will replace all occurences of the studio field to the new field.

**HOWEVER, PLEASE NOTE THAT:** using the above script can be dangerous depending on the field name. Before you have any view changes, you have to first check the field names.

For example:  
- The client has created 2 studio fields: x_studio_data and x_studio_data_lines
- Let's say you want to migrate x_studio_data to new field: data_content and x_studio_data_lines to data_lines
- When you run script for view change for x_studio_data to data_content, it will replace across all views, that means x_studio_data_lines will be converted to => data_content_lines
- Later on there will be error saying the field name data_content_lines don't exist

Please make sure that you understand everything before you change anything as these scripts are directly impacting the database (bypassing the framework, so checking/validation is done on database only).

