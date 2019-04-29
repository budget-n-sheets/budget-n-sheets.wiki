Use **Cash Flow** to observe and plan ahead what your total balance will look like in the next days.

### Example
Open the [Example](https://docs.google.com/spreadsheets/d/1hNGNH3RE22wq6DVbtGtA8rPwQiCzU4AsXijHioq7fro/) and compare transactions from the month-sheet **May** and the transcriptions in sheet **Cash Flow**. The initial balance for each account is 100.00, so the total balance is 200.00 on day 1.

For each day, the column **balance** displays the _total balance_ after all transactions for the day. So, if you have 200.00 on day 2, withdraw 100.00, the total balance in the end of day 2 will be 100.00.

Notice: Cash Flow is all about the _total balance_. So it doesn't matter, for example, if account A balance is -100.00 and account B balance is 200.00, but more importantly, the _total balance_ is 100.00, so you still have cash (or not).

Moreover, Cash Flow allows you to **plan ahead** your balance: for periodic income/expenses, the _total balance_ is periodic as well. But for day X, if you have an unexpected high income/expense, you can put the value in Cash Flow and watch what the total balance will be like in the day but also in the following days.

## How to
Let's say you want to update the cash flow for month May. There is two ways to update the cash flow:
#### Month-sheet
1. Select the sheet **May**.
2. Click Add-ons > Budget n Sheets > Tools > Update cash flow.

#### Cash Flow sheet
1. Select the sheet **Cash Flow**.
2. Click on any range for table **May**.
3. Click Add-ons > Budget n Sheets > Tools > Update cash flow.


## Calendar events in cash flow

See [Bill Calendar - Activate](Bill-Calendar#activate).

A calendar event will be included in the cash flow if it has in the description a value or a custom tag.

### By value

Valid formats for values are `$0.00` (positive) and `-$0.00` (negative). Examples: `$12.34`, `-$56.78`, `$1234.56`, `-$7890.12`.

If the description has more than one value following the format, only the first value will be used.


### By tags

In this case, the add-on uses the average value of your custom tag to put in the cash flow. It will occur if the description doesn't have a value in the format above, but has a custom tag you created.

For example, if you have a custom tag `Electricity bill #ebill`, and the actual average value of it is -100.00. In the description of the event, you don't put a value, because the electricity bill is different for every month. But you can use the average value to work out your cash flow. So you put the tag `#ebill` in the description.


## References
* [Google Calendar Help Center](https://support.google.com/calendar/)
* [Create a new calendar](https://support.google.com/calendar/answer/37095)
* [Create an event](https://support.google.com/calendar/answer/72143)
* [Create a recurring event](https://support.google.com/calendar/answer/37115)
