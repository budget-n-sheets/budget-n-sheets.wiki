# Getting Started

**Budget n Sheets** is an add-on to create budget sheets where you can annotate expenses, income, and transactions. Unlike traditional budget spreadsheets *templates*, the add-on is capable of updating the layout of the spreadsheet, thus offering new format, calculations, and features, whereas the former is *static*.

## 0. Intro to Google Sheets

For an intro with Google Sheets, watch [**Google Sheets - Full Course**](https://youtu.be/N2opj8XzYBY?t=640) (0:10:40 - 0:23:02, ~12 min) video by **freeCodeCamp.org**. The time interval covers the essentials for you to get started with Google Sheets and Budget n Sheets. The following (selected) topics are great too:

- [0:10:40](https://www.youtube.com/watch?v=N2opj8XzYBY&t=640) Anatomy of a Spreadsheet
- [0:15:48](https://www.youtube.com/watch?v=N2opj8XzYBY&t=948) Data types
- [0:49:31](https://www.youtube.com/watch?v=N2opj8XzYBY&t=2971) Copy & Pasting Data
- [1:01:52](https://www.youtube.com/watch?v=N2opj8XzYBY&t=3712) Selecting & Moving Data


You are encouraged to watch the full video to learn how to format data, write formulas, and build charts. Those are valuable skills on its own, and they will also be handy for you to analyze your own budget later on.


## 1. Install the Add-on

Visit the [Google Workspace Marketplace](https://workspace.google.com/marketplace/app/budget_n_sheets/628594713587) and click **Install** to install Budget n Sheets. Open a new Google Sheet to use the add-on: [sheets.google.com/create](https://sheets.google.com/create).

An explanation of each permission required by the add-on can be found at ["What are all these permissions?"](Access-to-your-Account#what-are-all-these-permissions).


## 2. Start a Budget Sheet

> **Notice** If the "Start budget sheet" dialog doesn't display correctly, see [Fix issues with multiple Google accounts](https://www.budgetnsheets.com/support/known-issues/apps-script-issue-69270374).

1. Create a new spreadsheet from the URL [sheets.google.com/create](https://sheets.google.com/create).
2. Click **Extensions** > **Budget n Sheets** > **Start budget sheet**.
3. Choose the settings of your spreadsheet:

Settings | Description
----|----
**Financial year** | The budget sheet is annual.
**Initial month** | The starting month to start annotating transactions in the spreadsheet. You can change this later if necessary.
**Accounts** | You can set up to 5 accounts. An **Account**, in most cases, represents a bank account. Each account has its own table where you annotate payments and (bank) transactions (like wire transfer, withdrawal, and deposits).

It is not possible to change the **financial year** and the **number of accounts** later. But don't worry: start a new budget spreadsheet whenever necessary.

4. Click **Build** to continue. Wait until the add-on finishes assembling your new spreadsheet.


## 3. Play Quickstart Demos

Once your new budget sheet is ready, open the **Quickstart** sidebar to play demos of how to use the annotate transactions and use the add-on.

1. Click **Extensions** > **Budget n Sheets** > **More** > **Show Quickstart**.
2. Click the *play* button to start a demo.


## 4. The Basics

### Decimal Separator

For all numbers, use either "**.**" (dot) or "**,**" (comma) as decimal separator according to your spreadsheet's location. The add-on will be using the same separator.


### Plus and Minus Signs

The following *sign convention* is applicable across all spreadsheets and add-on functions, calculations, and features.

* Enter a **positive number** when a value is **towards** your balance. For example: income, paychecks, refunds, credit, deposits to your account, wire transfer to your account.
* Enter a **negative number** when a value is **outwards** your balance. For example: expenses, debits, withdrawals from your account, wire transfer from your account.

The spreadsheet uses the **financial format** `(1.23)` for numbers, but you enter a negative number the usual way: with a "**-**" minus sign `-1.23`.


### Protected Sheets and Ranges

Do **not** edit protected sheets and ranges! Whenever you try to edit a protected sheet/range, the spreadsheet will show a "Heads up!" warning.

Some actions are safe despite the warning: show/hide tabs, expand/collapse column and row groups, show/hide columns and rows.

Sheets and ranges are protected because the add-on expects them to be there when a new update to the layout is available and ready to be applied. A missing sheet or range may break the update process.