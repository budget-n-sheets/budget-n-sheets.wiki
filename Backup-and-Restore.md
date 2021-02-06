# Backup and Restore
You can back up transactions, tags, cards, and settings to your Gmail and save to your Google Drive. You can restore your backed-up information to a new spreadsheet.

The size of the backup varies by spreadsheet and settings.

**Notice** You need to be an [admin](Admin-and-Editors-Roles) of the budget spreadsheet to back up the data and settings.

### What gets backed up
* Jan, ..., Dec transactions
* Cards transactions
* Tags
* Accounts and Cards
* Add-on settings

You need to make a password to encrypt your backup. Your password must contain:

- At least 12 characters long
- At least one lowercase letter
- At least one uppercase letter
- At least one number
- At least one symbol  
  The allowed symbols are: ~ ! @ # $ % ^ * - _ = + [ { ] } / ; : , . ?

**If you lose your password, you will not be able to restore the backup.**

## Back up data and settings

1. Click **Add-ons** > **Budget n Sheets** > **Change settings** > **Backup**.
2. Click **Back up now** to create a backup.
3. Make a new password when asked.

The backup file is sent to your email address.


### "Something went wrong. Try again later."
The error message is displayed when:
* The add-on is not installed in the spreadsheet.
* User is not the [admin](Admin-and-Editors-Roles).
* Add-on is not up to date.
* User exhausted its [daily quota of Google Services](https://developers.google.com/apps-script/guides/services/quotas).


## Restore backed-up data and settings
To restore a backed-up budget spreadsheet to a new spreadsheet, follow the steps:
1. [Save](https://support.google.com/mail/answer/30719) or [upload](https://support.google.com/drive/answer/2424368) your backup to your Google Drive account.
2. Create a new spreadsheet from the URL [sheets.google.com/create](https://sheets.google.com/create).
3. Click **Add-ons** > **Budget n Sheets** > **Start budget sheet**.
4. In **Let's get started**, select **Restore your data**.
5. In **Restore from backup** screen, click **Select backup**.
6. Use Google Picker to locate and select the backup. 
7. Enter the password of your encrypted backup.  
  If your backup was made in versions prior to v0.38.0, it is not encrypted.
8. Review the summary of the backup and click **Restore**.
