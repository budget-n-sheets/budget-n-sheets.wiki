## Interactive Quickstart

Try the new interactive quickstart with the add-on: Click **Add-ons** > **Budget n Sheets** > **Show quickstart**. For each section, you can click a play button so the add-on post and highlights an example in the spreadsheet.


# 1. Start a budget spreadsheet

> **Notice** Read [Notice to X-Frame-Options Policy](https://github.com/guimspace/budget-n-sheets/wiki/Notice-to-X-Frame-Options-Policy) if you are having issues to start a budget sheet.

1. Create a new spreadsheet from the URL [sheets.google.com/create](https://sheets.google.com/create).
2. Click Add-ons > Budget n Sheets > Start budget sheet.
3. Choose the specs of your spreadsheet:
  * **Financial year** The year of the transactions.
  * **Initial month** The starting month to enter transactions in the spreadsheet.
  * **Accounts** The number of accounts.


# 2. Registering transactions

> **Decimal separator** Use `.` (dot) or `,` (comma) as decimal separator accordingly to your spreadsheet locale.

### General expenses

Register expenses:

		Wallet
		day		transaction			value		tags
		2		Coffee shop			-7.00

		Account 1
		day		transaction			value		tags
		3		Pizza				-11.00


### Ignore an expense

Use the tag `#ign` to ignore an expense in the accounting.

		Account 1
		day		transaction			value		tags
		3		Pizza				-11.00
		3		Pizza				-55.00		#ign

Ignored expenses are not accounted in the total of expenses.


### Bank transactions

		Account 1
		day		transaction			value		tags
		2		Transfer to Amy			-100.00		#trf
		3		Transfer from Amy		100.00		#trf
		5		Deposit				100.00		#dp
		7		Withdrawal			-100.00		#wd


### Register income

		Account 1
		day		transaction			value		tags
		7		Paycheck			1000.00		#rct #trf

Use the tag `#rct` along with one of the tags `#ign`, `#trf` or `#dp`. 


### Make use of tools

#### Sort registry

1. Click Add-ons > Budget n Sheets > Sort registry.

#### Update cash flow

1. Click Add-ons > Budget n Sheets > Update cash flow.
2. Select the tab _Cash Flow_.



# 3. Custom tags

1. Select the sheet **Tags**.
2. Create a new tag by entering the details below in an empty row.  

		Name			Pizza
		Category		Food and supply
		Code			pizza

3. Select a month sheet.  
4. Add the tag to the registry  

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

6. Select the sheet **Tag** and view the new stats for the tag.


# 4. Adjust account balance

You can track bank account balance along with the bank transactions.

1. Click Add-ons > Budget n Sheets > Open Accounts & Cards panel.
2. Select an account to correct the balance value.
3. Choose the **Initial month** of the account.
3. Update the **Balance** value.
4. Click on the button **Save**.



# 5. Add (credit) cards

You can track credit card transactions and balances in a dedicated sheet.

1. Click Add-ons > Budget n Sheets > Open Accounts & Cards panel.
2. Click on **+ Add card**.
3. Choose a name and a code for your card.

	Example:

		Name	My preferred card
		Code	BISA1234

4. Select the tab _Cards_.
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

	In the example, the entries of days `-29`, `-27` and `-23` indicates that they occurred one or more months earlier (for example, in April); the card bill "closed", so the transactions go to the next bill (May).

6. Click Add-ons > Budget n Sheets > Sort registry.



# 6. Basics

## Protected sheets and ranges

Basic rule: Do **not** edit protected sheets and ranges!

### Do

- Hide/show sheets/columns/rows.
- Format ranges from the menu **Format**.
   - Except for __Merge cells__ option.
- Expand/collapse groups of columns/rows.
- Add/remove a group of columns/rows.

### Don't

- Edit formulas/functions
- Merge/unmerge cells
- Insert/delete sheets/columns/rows

**Q:** Why shouldn't I edit protected sheets/ranges?  
**A:** Editing protected sheets and ranges can break the spreadsheet's functionality, the add-on may not work properly; [updates](Updates-&-Maintenance) to the spreadsheet can fail as well.


## Formulas and accounting

See [**Calculus**](Calculus).


## Plus and minus signs

		Minus sign (decreases your balance)
		Pizza					-10.00
		Withdrawal				-10.00
		Transfer from me to Amy			-10.00

		Plus sign (increases your balance)
		Refund					10.00
		Paycheck				10.00
		Deposit					10.00
		Transfer from Amy to me			10.00


***

### Was this helpful?

We will use the information you give us to help address technical issues and to improve the wiki.

#### - [Yes](https://docs.google.com/forms/d/e/1FAIpQLSdjdsO0D6rtyuhhBUM8fhbwyPCzpGLGVfcH9-cm3_UUwuedyA/viewform?usp=pp_url&entry.1588138887=Yes)
#### - [No](https://docs.google.com/forms/d/e/1FAIpQLSdjdsO0D6rtyuhhBUM8fhbwyPCzpGLGVfcH9-cm3_UUwuedyA/viewform?usp=pp_url&entry.1588138887=No)