# Notice to X-Frame-Options Policy

Due to the bug 69270374 with Google Sheets [1], users with multiple Google accounts signed in at once [2] on a browser may experience issues while running the add-on, mainly during the start of a new budget sheet.

> **Notice** The bug 69270374 is not exclusive to add-on Budget n Sheets: it affects all add-ons installed whenever the user has multiple accounts signed in.

If you see the messages "Blocked by X-Frame-Options Policy" or "drive.google.com refused to connect.", you are affected by the bug. **To mitigate the issue, use the browser in private/incognito mode**, and try again.

The following are alternative approaches suggested to mitigate the issue:
- Sign out all other Google accounts temporarily and sing in ONLY with the account that has the add-on installed and authorized.
- Use a spreadsheet you own to start a budget sheet.


## References
1 - Google Issue Tracker - [Bug 69270374](https://issuetracker.google.com/issues/69270374)  
2 - Google Account Help - [Sign in to multiple accounts at once](https://support.google.com/accounts/answer/1721977)