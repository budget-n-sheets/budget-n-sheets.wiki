# What are all these permissions?
See below for an explanation of permissions as listed in [Apps with access to your account](https://myaccount.google.com/permissions):


### Google Calendar
Read and modify calendar events from selected calendar in the **Settings** sidebar.


### Google Docs
View and modify spreadsheet to keep format fancy and formulas working.


### Basic account info
* **View your email address:** See **Additional access**.
* **Know who you are on Google:** To verify ownership of the spreadsheet.

### Additional access
* **Allow this application to run when you are not present:** Budget n Sheets executes routine maintenance, like applying updates, formatting the registry and keeping the cash flow updated.

* **Send email as you:** Budget n Sheets will send email as you to you when it is updated and needs you to re-authorize it to run on your behalf. For example, when the **Cash Flow** feature didn't exist, the add-on didn't need access to your Google Calendar. By adding the feature, you would receive an email about re-authorization.

# Can you trust Budget n Sheets add-on?

The add-on is open-source, so every [change commited](https://github.com/guimspace/budget-n-sheets/commits/master) to the code is in full public view. You can even download and use the code in your own spreadsheet.

There is no intention _ever_ to [monetize](Frequently-Asked-Questions#how-do-you-profit) the add-on. It started as a personal project and it still remains the same, so there is no interest in data mining.

It is perfectly fine to question the trustworthiness. Before an add-on is listed in the Chrome Web Store, an add-on curator from Google will [review](https://developers.google.com/gsuite/add-ons/how-tos/publishing-editor-addons) the add-on. After that, it is necessary to pass a [oauth client verification](https://developers.google.com/apps-script/guides/client-verification) where all scopes - like mail service - and privacy policy are reviewed.

## References
- [Google Account Sign-in & Security](https://myaccount.google.com/security)
    - [Apps with access to your account](https://myaccount.google.com/permissions)
- [Google Account Help](https://support.google.com/accounts)
    - [Apps with access to your account](https://support.google.com/accounts/answer/3466521)
- [Docs editors Help](https://support.google.com/docs)
    - [Use add-ons & Apps Script](https://support.google.com/docs/answer/2942256)
