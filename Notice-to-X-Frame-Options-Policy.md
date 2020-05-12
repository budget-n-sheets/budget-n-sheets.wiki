Due to the bug 69270374 with Google Sheets [1], users with multiple Google accounts signed in at once [2] on a browser may experience issues while running the add-on, mainly during the start of a new budget sheet.

If you see any of the messages "Blocked by X-Frame-Options Policy", "drive.google.com refused to connect." or "Something went wrong", you are affected by the bug. See steps below on how to mitigate the issue.

The following steps are recommended to mitigate the issue:
- Use the browser in private/incognito mode (suggested). **[recommended]**
- Sign out all other Google accounts temporarily and sing in ONLY with the account that has the add-on installed and authorized. For more details, visit: [Use add-ons & Apps Script](https://support.google.com/docs/answer/2942256).
- Use a spreadsheet you own to start a budget sheet. Using a file owned by someone else can cause unexpected problems. You can create new spreadsheets from the URL [sheets.google.com/create](https://sheets.google.com/create).

It is important to note that the bug 69270374 is not exclusive to add-on Budget n Sheets, but it is affecting all add-ons where the user has multiple accounts signed in.

### References
1 - Google Issue Tracker - [Bug 69270374](https://issuetracker.google.com/issues/69270374)  
2 - Google Account Help - [Sign in to multiple accounts at once](https://support.google.com/accounts/answer/1721977)