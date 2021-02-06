# Accounts

## Edit Account

You can edit the name, initial month, and initial balance of an account.

1. Click **Add-ons** > **Budget n Sheets** > **Open panel** > **Accounts & Cards**.
2. Select the panel **Accounts**.
3. Select an account in the list.
4. Edit the details and click **Save**.

By changing an account's name, you also need to update the name in the description of [the calendar events synced](Changing-Settings#financial-calendar) with the spreadsheet.

On the **initial month**, the account's balance is set to the value of the **initial balance**. From the initial month and onward, all account transactions update the balance, and the balance is chained from one month to the following. The balance of months prior to the initial month have balance set to zero, they don't affect following months.

### Example:

- **Initial month:** March
- **Initial balance:** 100.00

Month | Starting balance | Ending balance
------|------------------|---------------
January | 0.00 | 20.00
February | 0.00 | 30.00
**March** | 100.00 | 110.00
**April** | 110.00 | 120.00
**May** | 120.00 | 130.00
... | ... | ...

