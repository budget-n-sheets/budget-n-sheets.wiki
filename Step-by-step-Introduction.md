# 1. Start a budget spreadsheet

1. Open Google [Sheets](https://docs.google.com/spreadsheets/u/0/) and start a blank spreadsheet.
2. Click Add-ons > Budget n Sheets > Start budget spreadsheet.
3. See below an explanation of some options in **Specs**:
  * **Financial year** Choose the year of the transactions.
  * **Initial month** This option affects formulas and calculus. For example, the average of monthly expenses is from the initial month to December.
    * **Accounts** This option reproduces tables to register bank transactions, so you can select an equal number of bank accounts you own.

At this point, the add-on will start to import and format your new budget spreadsheet. It may take up to two minutes to finish the process.



# 2. Registering transactions

### General expenses

1. On the sheet tab, select the tab in green.
2. Simply register an expense in table _Wallet_:

		Wallet
		day		transaction			value		tags
		2		Coffee shop			-7.00


3. Now, register another expense in another table:

		Account 1
		day		transaction			value		tags
		3		Pizza				-11.00

Notice how the value of **Expenses** in the header is updated.


### Ignore an expense

1. Add a registry of an (ignored) expense:

		Account 1
		day		transaction			value		tags
		3		Pizza				-11.00
		3		Pizza				-55.00		#ign

The value of **Expenses** is not updated. As an example, this is handy when you pay for the whole pizza (-66.00), but your friends give their share (-55.00) to you in cash. So only -11.00 should be accounted as an expense.
The code `#ign` is a builtin **tag**.


### Bank transactions

1. Register some bank transactions:

		Account 1
		day		transaction			value		tags
		3		Pizza				-11.00
		3		Pizza				-55.00		#ign
		2		Transfer to Amy			-100.00		#trf
		3		Transfer from Amy		100.00		#trf
		5		Deposit				100.00		#dp
		7		Withdrawal			-100.00		#wd

The codes `#trf`, `#dp` and `#wd` are builtin **tags**.


### Register paycheck

1. Register your paycheck:

		Account 1
		day		transaction			value		tags
		3		Pizza				-11.00
		3		Pizza				-55.00		#ign
		2		Transfer to Amy			-100.00		#trf
		3		Transfer from Amy		100.00		#trf
		5		Deposit				100.00		#dp
		7		Withdrawal			-100.00		#wd
		7		Paycheck			1000.00		#rct#trf

	In the example, the paycheck (`#rct`) is credit via a bank transfer (`#trf`). If you receive the paycheck via a deposit, then use tag `#dp`.

2. On the sheet tab, select the tab _Summary_. Observe column **Income**.


### Make use of tools

#### Format registry

1. Click Add-ons > Budget n Sheets > Tools > Format registry.
	* All tables are sorted in ascending order by day.
	* Bank transactions are colored in light purple.
	* Ignored expenses are colored light gray.

#### Update cash flow

1. Click Add-ons > Budget n Sheets > Tools > Update cash flow.
2. On the sheet tab, select the tab _Cash Flow_.
3. Search for the respective table of the tab in green.



# 3. Custom tags

1. On the sheet tab, select the tab in green.
2. Click Add-ons > Budget n Sheets > Open tags dashboard.
3. Click on the button **New Tag**.
4. Create the following tag:

		Name			Pizza
		Description
		Keyword		pizza
		Category		Food and supply

5. Close the _Tags dashboard_.
6. Add the tag to the registry

	From:

		Account 1
		day		transaction		value		tags
		3		Pizza			-11.00
		3		Pizza			-55.00		#ign

	To:

		Account 1
		day		transaction		value		tags
		3		Pizza			-11.00		#pizza
		3		Pizza			-55.00		#ign

7. Open the _Tags dashboard_ (step 2).
8. Click on the tag **Pizza** in the list to view stats.



# 4. Fix account balance

You can track bank account balance along with the bank transactions.

1. Click Add-ons > Budget n Sheets > Open tables panel.
2. Select an account to correct the balance value.
3. Choose the **Initial month** of the account.
3. Update the **Balance** value.
4. Click on the button **Save**.



# 5. Add (credit) cards

You can track credit card transactions and balance in a dedicated sheet.

1. Click Add-ons > Budget n Sheets > Open tables panel.
2. Click on **+ Add card**.
3. Choose a name and a code for your card.

	Example:

		Name	My prefered card
		Code	VISA1234

4. On the sheet tab, select the tab _Cards_.
5. Add some credit card transactions:

		April
		day		transaction			card			value		tags
		23		Online shopping	1/5		VISA1234		-34.00

		May
		day		transaction			card			value		tags
		3		Pizza				VISA1234		-11.00
		3		Pizza				VISA1234		-55.00		#ign
		-29		Online shopping			VISA1234		-123.00
		-23		Online shopping	2/5		VISA1234		-34.00
		-27		Grocery shop			VISA1234		-45.00

	In the example, the registries of days `-29`, `-27` and `-23` indicates that they occurred one or more months earlier (for example, in April); the card bill "closed", so the transactions go to the next bill (May).

6. Click Add-ons > Budget n Sheets > Tools > Format registry.



# 6. Basics

## Protected sheets and ranges

The basic rule is: Do **not** edit protected sheets and ranges!

### What you can do

- Hide/show sheets/columns/rows.
- Format ranges from the menu **Format**.
   - Except for __Merge cells__ option.
- Expand/collapse groups of columns/rows.
- Add/remove group of columns/rows.

### What you should not do

- Edit formulas/functions
- Merge/unmerge cells
- Insert/delete sheets/columns/rows

### But why?

Editing protected sheets and ranges can break the spreadsheet's functionality, the add-on may not work properly and [updates](Add-on-Updates-&-Maintenance#updates) to the spreadsheet can fail as well.

### Workaround example

You can insert a new sheet and make a cell reference to the (protected) range containing the values you want to work on.


## Plus and minus signs

		Minus sign
		Pizza					-10.00
		Withdrawal				-10.00
		Transfer from me to Amy			-10.00


		Plus sign
		Refund					10.00
		Paycheck				10.00
		Deposit					10.00
		Transfer from Amy to me			10.00
