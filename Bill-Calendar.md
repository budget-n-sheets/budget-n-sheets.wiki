Budget n Sheets is integrated with Google Calendar: calendar events of bills, income and expenses are used in the [cash flow](Cash-Flow) and can be automatically posted in the month-sheet to keep your budget spreadsheet history complete.


## Activate
1. [Create a new calendar](https://support.google.com/calendar/answer/37095) for bills (income, expenses, transfers, deposits, general transactions...).
2. Open your Budget n Sheets budget spreadsheet.
3. Click Add-ons > Budget n Sheets > Edit settings.
4. Choose settings for **Bill Calendar**:
   * **Calendar** Select the calendar you created in step 1.
   * **Post events from calendar in month-sheet.** The add-on will automatically post the event in your month-sheet. More details later.
   * **Include events from calendar in cash flow.** Calendar events for bills are included in the cash flow.
5. Click on **Save** button.

**Note** The calendar does not create or delete calendar events. It may modify the description of an event if it is used in an operation.


## Calendar events filter
Budget n Sheets doesn't work on every events from the calendar, but instead it is designed to pick the events that _you_ want to include in your budget spreadsheet.

* The add-on filters calendar events by ownership, date, title and description.
* The title of the event is used as the name of the transaction.
* The description may have the name of an account/table, a value, tags and the marker '@ign'.

### Example: simple event

1. On [**Activate**](#activate), select the option **"Include events from calendar in cash flow."**
2. [Create a calendar event](https://support.google.com/calendar/answer/72143):
   * Title: Test example
   * Description
    ```
    Bank A
    $123.45
    lne@
    ```
3. Select the sheet **Cash Flow**.
4. Select any range for the same month of the event from step 2.
4. Click Add-ons > Budget n Sheets > Tools > Update cash flow.

Now, there should be a transaction named "@Test example" on the same day of the calendar event, and the value "123.34" in column **flow** as well.


## Calendar events in cash flow
See [Cash Flow - Calendar events in cash flow](Cash-Flow#calendar-events-in-cash-flow).


## References
* [Google Calendar Help Center](https://support.google.com/calendar/)
* [Create a new calendar](https://support.google.com/calendar/answer/37095)
* [Create an event](https://support.google.com/calendar/answer/72143)
* [Create a recurring event](https://support.google.com/calendar/answer/37115)
