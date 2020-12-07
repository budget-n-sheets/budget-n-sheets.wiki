# Backup and Restore

## Backup
You can create backups as long as the add-on is active in the budget spreadsheet and you are the admin of the spreadsheet.

To create a backup,
1. Click **Add-ons** > **Budget n Sheets** > **Change settings** > **Backup**.
2. Click **Back up now** to create a backup.

A backup contains the following data:
* transactions from Jan, ..., Dec,
* transactions from Cards,
* all your tags from Tags,
* accounts and cards information,
* add-on settings.

Important notes regarding your backup file:
* The backup file is **NOT encrypted**! [Secure your Google Account](https://myaccount.google.com/security-checkup).
* The backup is a text file, and changing its content can impact the integrity and corrupt it.

### Error message "Something went wrong. Try again later."
The error message "Something went wrong. Try again later." is displayed in the following conditions:
* Add-on is not active in the budget spreadsheet.
* User is not the [admin](Admin-and-Editors-Roles).
* Add-on is not up to date.
* User exhausted its [daily quota of Google Services](https://developers.google.com/apps-script/guides/services/quotas).


## Restore
You can restore a backup as long as you are the owner of the spreadsheet. You can restore backups in new budget spreadsheets.

To restore a backup:
1. Upload your backup to your Google Drive account.
2. Create a new spreadsheet.
3. Click **Add-ons** > **Budget n Sheets** > **Start budget sheet**.
4. In the **Let's get started** section, select **Restore your data**.
5. In the **Restore from backup** dialog, click **Select backup**.
6. Use the Google Picker to locate and select your file.
7. Review the summary of the backup and click **Restore**.
