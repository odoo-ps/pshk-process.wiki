# Moving from Saas DB to SH

Pre-requisite: Having Github Account & Odoo SH Account

## For FC

Once client has confirmed they want to move from a Saas DB to SH Database, and has confirmed the payment(subscription) to SH, you can create 2 tickets:

1. Ticket 1: **Creating Odoo SH Project**. TC will take the task, move it to Help & Training. When done, TC will alert you that project has been created and added you to the list of users. This ticket is usually resolved quickly.
2. Ticket 2: **Migrating Developments**. If there are developments attached to the Saas DB, note that these have to be migrated to SH version as well. From this ticket, you will be given an estimation of time and LOC. The LoC here would refer to the **NEW LOC AFTER MIGRATION, NOT ADDITIONAL LOC**.

## For TC
For ticket 1, you can refer to this [documentation](https://github.com/odoo-ps/pshk-process/wiki/Creating-SH-Project)

For ticket 2, here are the processes involved:

1. Install odev tool. Details [here](https://github.com/odoo-ps/psbe-ps-tech-tools/tree/odev).
2. Have a look into the export function of odev `odev export -h`
3. The General format of the command is: `odev export <URL> --path <output path> --login <one of user's email> --password <trigram/password> --platform sh -m <module1,module2,module3>

Might take some time because it will also include `studio_customization`, and `__export_module__` automatically but you can ignore these when converting.




