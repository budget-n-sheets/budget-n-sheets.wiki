# Accounts

## Edit Account

You can edit the name, initial month, and initial balance of an account.

1. Click **Extensions** > **Budget n Sheets** > **Open panel** > **Accounts & Cards**.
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


# Cards

All transactions with credit cards go in the **Cards** sheet. The column **card** is used to refer and sort to which card a transaction belongs to.

You can add up to 10 cards. Each card has a name, code, code aliases and credit limit.

Detail | Description
-------|------------
Name | Name your card for easy identification.
Code | This combination of letters and numbers that you create is used in the column **card**.
Aliases (optional) | Aliases are used for better sorting of transactions that belong to the same card. See practical [examples](Accounts-and-Cards#examples-tips-and-tricks) below.
Credit limit | The spreadsheet will try to calculate how much of the card's credit limit the transactions have consumed to far.

## Add Card

1. Click **Extensions** > **Budget n Sheets** > **Open panel** > **Accounts & Cards**.
2. Select the panel **Cards**.
3. Click **+ Add card**.
4. Fill in the form and click **Add**. **Code aliases** field is optional.

## Edit Card

1. Click **Extensions** > **Budget n Sheets** > **Open panel** > **Accounts & Cards**.
2. Select the panel **Cards**.
3. Select the card in the list.
4. Edit the details and click **Save**. **Code aliases** field is optional.

## Remove Card

1. Click **Extensions** > **Budget n Sheets** > **Open panel** > **Accounts & Cards**.
2. Select the panel **Cards**.
3. Find the card and click **Remove**.
4. Confirm you want to remove the card.


## Examples, Tips and Tricks

### Aliases for grouping

Use code aliases to sort credit card transactions in groups of a common spec or strategy. This groups can ease your look up and review later. For example, let's say your credit card has the code `MC1234`. You can create the aliases `MC1234E` and `MC1234D` for the following strategy:

Code/Alias | Strategy
-----------|---------
MC1234 | When using the (plastic) card in a [payment terminal](https://en.wikipedia.org/wiki/Payment_terminal).
MC1234E | For online transactions, e.g. you make a purchase or use a service online and entered the credit card number.
MC1234D | For transactions with a [digital card](https://en.wikipedia.org/wiki/Credit_card#Digital_cards) that is linked to (generated from) the principal card `MC1234`.