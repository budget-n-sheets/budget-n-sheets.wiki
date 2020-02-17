Sync your preferred financial Google Calendar to the budget spreadsheet! Budget n Sheets can post calendar events to the spreadsheet, and include them in the cash flow updates as well.

## Test it yourself

1. [Create a new calendar](https://support.google.com/calendar/answer/37095) for bills - or use your prefered calendar.
2. [Create an event](https://support.google.com/calendar/answer/72143):
```
Title:		Coffee shop

Description:	Bank A
		-$12.34
```

\* - Replace `Bank A` with the name of one of the [accounts](Step-by-step-Introduction#4-fix-account-balance) in the spreadsheet.  
\*\* - If your spreadsheet uses comma (`,`) as decimal separator, enter `-$12,34` instead.

3. Open the add-on settings: Add-ons > Budget n Sheets > Edit settings.
4. In the option **Calendar**, select the calendar from step 1.
5. Check the option **Sync calendar to cash flow**.
6. Select the sheet **Cash Flow** and locate the table of the respective month.
7. Click Add-ons > Budget n Sheets > Update cash flow.

If you check the option **Sync calendar to spreadsheet**, then, on the date of the event, the add-on will automatically post it in the spreadsheet.


## Create events

To sync a calendar event, some details are necessary in the description of the event. Details you may in the description are:
- Name of Account or code of Card
- Value in the format `$0.00; -$0.00`  
  **Examples** `$1.23`, `-$1.23`, `$1234.56`, `-$1234.56`
- Codes of tags with `#`  
  **Example** `#foo #bar`

The details can be anywhere in the description, and in any order. Only the first occurrence of each detail is used. For example, if the description has multiple values respecting the format, the first one will be evaluated.

#### Example of event

```
Title		Coffee addict

Date		May 4, 2019
		Weekly on Saturday

Description	-$12.34, Bank A
		
		I love saturdays!
		#coffee #weekly
```

## Mute events

A muted calendar event is not [synced with the spreadsheet](Add-on-Settings#sync-calendar-with-spreadsheet), nor [synced with the Cash Flow](Add-on-Settings#sync-calendar-with-cash-flow).

To mute a calendar event, add `@mute` anywhere in the description.

### Calendars and events not owned by you

If you select a calendar that you do not own, the events visible to you are posted in your spreadsheet, but they are not be muted. In this case, ask the owner of the calendar to mute the events if necessary.

Events that you are invited to are posted in your spreadsheet and muted, but the changes may reflect only to your calendar.


## References
* [Google Calendar Help Center](https://support.google.com/calendar/)

