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

You may question Budget n Sheets trustworthiness since it requires access to many Google services (for example, calendar, account info and mail) that are not related with budget spreadsheets. In fact, the core of Budget n Sheets needs access only to Google Docs service. So what are the other permissions?

If there were no access to services, Budget n Sheets wouldn't be an add-on but another budget spreadsheet template to be downloaded from a gallery. The purpose of Budget n Sheets is more than simply import and [update](Add-on-Updates-&-Maintenance#updates) a budget template, but it adds tools and automate many tasks to enriches the spreadsheet usage.

### Timeline
In the beginning, Budget n Sheets only needed access to Google Docs service so it could import budget template and format it for you. The permission also allows tools to format the tables and add lines.

Next, triggers were added to fire once and a while to format the spreadsheet. This is why Budget n Sheets "run when you are not present".

Later on, along with the introduction of [cash flow](Cash-Flow) was the access to your Google Calendar, so bill events from your calendar could be accounted in the calculations.

Most recently, it was required permission to "send email as you", so the add-on will send an email to you whenever it needs re-authorization to the [scheduled maintenance](Add-on-Updates-&-Maintenance#maintenance) continue.


### Can you trust?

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
