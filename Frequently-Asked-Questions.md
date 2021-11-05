### Add-on
* [Why is my add-on not updating?](#why-is-my-add-on-not-updating)
* [Is it free to use/ad-free/open source?](#is-it-free-to-usead-freeopen-source)
* [How do I deactivate/uninstall the add-on?](#how-do-i-deactivateuninstall-the-add-on)
* ["You do not have access to perform that action."](#you-do-not-have-access-to-perform-that-action)
* [Can I import/sync transactions with my bank account?](#can-i-importsync-transactions-with-my-bank)

### Spreadsheet
* [My spreadsheet takes several seconds to calculate or load](#my-spreadsheet-takes-several-seconds-to-calculate-or-load)
* [My spreadsheet isn't calculating](#my-spreadsheet-isnt-calculating)
* [Why is this range/sheet protected?](#why-is-this-rangesheet-protected)
* [What is "Last edit was made seconds ago by anonymous"?](#last-edit-was-made-seconds-ago-by-anonymous)

### Privacy and Security
* [What are all these permissions?](#what-are-all-these-permissions)
* [How can I contribute?](#how-can-i-contribute)

***


# Add-on

### Why is my add-on not updating?
When a new version of the add-on is released, it is necessary to re-open the spreadsheet in order to allow the add-on to be updated. After updating the add-on, there may be changes to be applied to the spreadsheet: those are applied automatically, but you can manually start the update by clicking **Add-ons > Budget n Sheets > About the add-on**. You will see the dialog "About the add-on" when the changes are done.

If you keep seeing the message "Please re-open the spreadsheet to update the add-on.", wait a few minutes to try again, or [report a problem](https://www.budgetnsheets.com/contact).


### Is it free to use/ad-free/open source?
Yes, yes and yes. The add-on does **not** run ads, there is no intention _ever_ to monetize the add-on, and the source-code is available at https://github.com/guimspace/budget-n-sheets.


### How do I deactivate/uninstall the add-on?
See [Deactivate or Uninstall](Deactivate-or-Uninstall).


### "You do not have access to perform that action."
The error message _"You do not have access to perform that action. Please ask the owner of this item to grant access to you."_ is showed under two circumstances:

1. The user doesn't have the add-on installed and authorized. Install and authorize the add-on to fix the error message. Notice that if the user is an editor of the spreadsheet, [group roles](Changing-Settings#group) are in place.
2. The user has [multiple Google accounts signed in at once](https://support.google.com/accounts/answer/1721977). In this instance, it is recommended the user use the browser in incognito/private mode. Read more [here](https://www.budgetnsheets.com/notice-to-x-frame).


### Can I import/sync transactions with my bank?
No, the add-on doesn't import or sync any data with third-parties like banks.

***


# Spreadsheet

### My spreadsheet takes several seconds to calculate or load
1. Click **File** > **Spreadsheet settings** > **Calculation**.
2. Choose settings for **Recalculation**: On change and every hour.


### My spreadsheet isn't calculating
1. Select the tab for the respective month where formulas are not updating.
2. Click **Add-ons** > **Budget n Sheets** > **More** > **Resume month**.


### Why is this range/sheet protected?
Editing protected sheets and ranges can break the spreadsheet's functionality, the add-on may not work properly and updates to the spreadsheet can fail as well.  

You always can expand or collapse groups of rows and columns, hide/show sheets and hide/show rows/columns.

Read more: [Protected sheets and ranges](Step-by-step-Introduction#protected-sheets-and-ranges).


### "Last edit was made seconds ago by anonymous"
The add-on has [custom functions](https://github.com/guimspace/budget-n-sheets/blob/master/src/custom_functions.js) for specific calculations. The custom functions re-calculates when you open or change the spreadsheet, and [they run as anonymous](https://developers.google.com/apps-script/guides/services/authorization#permissions_and_types_of_scripts).

***


# Privacy and Security

### What are all these permissions?
See [Access to your Account - What are all these permissions?](Access-to-your-Account#what-are-all-these-permissions).


### How can I contribute?
Currently, I'm not accepting contributions to the code as the add-on is being developed internally. You can donate to the developer [here](https://www.budgetnsheets.com/donate).