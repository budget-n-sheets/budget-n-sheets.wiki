# Annotating Transactions

There are two places where you will be annotating transactions: in the monthly sheets **Jan**, **Feb**, ..., **Dec**, and in **Cards**. Transactions with cash or via bank account goes in the monthly sheets. And transactions via credit cards go in the **Cards** sheet.


## Cash and (Bank) Account
In the monthly sheets, payments in cash go in the **Wallet** table, and bank transactions go in the respective account table.

### Expenses

Annotate your first expense:

day | description | value | tags
--|--|--|--
11 | Pizza | -10.00 | #pizza

Here, `#pizza` is a tag. Read more about tags at [Using Tags].

### Ignore a Value

Now, imagine the pizza total was `-40.00` and you paid your friends' share - while they will be refunding you later. Enter the following in the table:

day | description | value | tags
--|--|--|--
11 | Pizza | -10.00 | #pizza
11 | Pizza, friends share | -30.00 | #ign

Here, `#ign` is a special tag. An entry with this tag has its value accounted in the **Balance**, but not in the **Expenses**.

### Bank Transactions

In an account table, you can annotate the following types of bank transactions: **withdrawals**, **deposits**, and **wire transfer**. Each one requires its special tag. See the example below:

day | description | value | tags
--|--|--|--
02 | Deposit | 10.00 | #dp
03 | Withdrawal | -10.00 | #wd
05 | Transfer to someone | -10.00 | #trf
07 | Transfer from someone | 10.00 | #trf

### Registering Income

Use the tag `#rct` to mark an entry as income. If the entry is within an account table, the tag must be combined with the tag #dp or #trf.


## Credit Card

Credit card payments and refunds go in the **Cards** sheet. Before registering transactions, you need to [add a **Card**](Accounts-and-Cards#add-card) for each credit card. Each **Card** is identified by its code.

### Payments

day | description | card | value | tags
--|--|--|--|--
11 | Pizza | MC1234 | -10,00 | #pizza
13 | Online shopping | MC1234O | -10,00

Here, `MC1234` is the code of a card, and `MC1234O` is its alias. A credit card refund goes like this:

### Refunds

day | description | card | value | tags
--|--|--|--|--
11 | Pizza | MC1234 | -10,00 | #pizza
13 | Online shopping | MC1234O | -10,00
17 | Online shopping refund | MC1234O | 10,00