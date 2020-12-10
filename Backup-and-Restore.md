# Backup and Restore
You can back up transactions, tags, cards, and settings to your Gmail and save to your Google Drive. You can restore your backed-up information to a new spreadsheet.

**Important:** Only [admins](Admin-and-Editors-Roles) are allowed to back up data and settings.

A backup contains the following information:
* transactions from Jan, ..., Dec,
* transactions from Cards,
* all your tags from Tags,
* accounts and cards information,
* add-on settings.

**Important notes regarding your backup:**
* The backup file is **NOT encrypted**! [Secure your Google Account](https://myaccount.google.com/security-checkup).
* The size of the backup varies by spreadsheet and settings.
* The backup is a text file, and changing its content can impact the integrity and corrupt it.


## Back up data and settings

1. Click **Add-ons** > **Budget n Sheets** > **Change settings** > **Backup**.
2. Click **Back up now** to create a backup.

Once the backup is complete, the file will be sent to your email address.


### Error message "Something went wrong. Try again later."
The error message is displayed in the following conditions:
* Add-on is not active in the budget spreadsheet.
* User is not the [admin](Admin-and-Editors-Roles).
* Add-on is not up to date.
* User exhausted its [daily quota of Google Services](https://developers.google.com/apps-script/guides/services/quotas).


## Restore backed-up data and settings
To restore a backed-up budget spreadsheet to a new spreadsheet, follow the steps:
1. [Save](https://support.google.com/mail/answer/30719) or [upload](https://support.google.com/drive/answer/2424368) your backup to your Google Drive account.
2. Create a new spreadsheet from the URL [sheets.google.com/create](https://sheets.google.com/create).
3. Click **Add-ons** > **Budget n Sheets** > **Start budget sheet**.
4. In the **Let's get started** section, select **Restore your data**.
5. In the **Restore from backup** screen, click **Select backup**.
6. Use Google Picker to locate and select the backup.
7. Review the summary of the backup and click **Restore**.
