Use **Google Calendar** to track your bills, pay day and expenses. Sync the financial calendar with the budget sheet to automatically post the events in the sheet and to project your balance for the following days.

## Set a financial calendar

1. [Create a new calendar](https://support.google.com/calendar/answer/37095) for bills - or use your existing preferred calendar.
2. In the budget sheet, click **Add-ons** > **Budget n Sheets** > **Change settings**.
3. Under "Financial Calendar",  click "Calendar" to change to your financial calendar.
4. Check the option "Sync calendar to cash flow".
5. Click **Save**.
6. Click the sheet **Cash Flow**.
7. Select the table for the month of the event.
8. Click **Add-ons** > **Budget n Sheets** > **Update cash flow**.

### Try it yourself

[Create an event](https://support.google.com/calendar/answer/72143):

```
Date:           Tomorrow
Title:		Coffeeshop

Description:	Account Abc
		-$12.34
```

> **Note** Replace `Account Abc` with the name of one of the accounts from your spreadsheet.  
> If your spreadsheet uses a comma (`,`) as decimal separator, enter `-$12,34` instead.


## Create events

In order to work with the add-on, an event requires at least two details: 1) the name of a table and 2) a value formatted, both in the description field of the event.

The details can be placed anywhere in the description, and in any order. Only the first occurrence of each detail is used. For example, if the description has multiple values formatted, the first occurrence will be used.

- **Table**
  - Wallet
  - Account: the exact name of the account
  - Card: the code or aliases of the card
- **Value**
  - Must be of formats: `$0.00`, `-$0.00`.  
    Examples:`$1.23`, `-$1.23`, `$1234.56`, `-$1234.56`.  
  - Use `,` (comma) according to your spreadsheet's locale.
- **Tags** (optional)
  - Must be prefixed with `#`.
  - Built-in tags are accepted: `#ign`, `#trf`, `#dp`, `#wd`, `#rct`.
  - Tags don't have any effects in the cash flow, but they are posted in the registry along with the other details.

### Example

```
Title		Coffee addict

Date		May 4, 2019
		Weekly on Saturday

Description	-$12.34, Account Xyz

		#coffee #weekly
```

## Mute events

A muted calendar event is not [synced with the spreadsheet](Add-on-Settings#sync-calendar-with-spreadsheet), nor [synced with the Cash Flow](Add-on-Settings#sync-calendar-with-cash-flow).

To mute a calendar event, add `@mute` anywhere in the description.

### Calendars and events not owned by you

If you are not the owner of the calendar, ask the owner of the calendar to mute events when necessary.

## Time zone

The add-on uses the time zone of the spreadsheet. If the selected financial calendar has a different time zone, you can [change the spreadsheet's time zone](https://support.google.com/docs/answer/58515). You only need to change the time zone if the cash flow update is always missing events.