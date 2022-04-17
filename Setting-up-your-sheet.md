*Read this in other languages: [русский](https://github.com/pavelmakis/telexpense/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D1%8B)*

After connecting the sheet to the bot, you need to configure it. The setup is similar to that in any other financial accounting application. Setting up is done once after copying the template.

## Initial setup

First of all, check the settings of the entire table. Go to `File` &rarr; `Settings`. On the `General` tab, make sure that the correct locale and time zone are set. On the `Calculation` tab, set the `Recalculation` to "On change or every hour".

<p align="center">
<img width="550" alt="Spreadsheet settings" src="https://user-images.githubusercontent.com/57861371/163719497-9713995b-b86d-470e-b07f-d7dd4600caf6.png">
</p>

## Setting currency and dates

<img align="right" width="150" alt="Currency and date settings" src="https://user-images.githubusercontent.com/57861371/163673482-3a7eb474-7cf9-4f68-9192-d422439676c1.png">

### Currency

Go to the "Preferences" sheet and look for the "Currency" block (E15:F22). The main currency of the sheet is highlighted in green. You can change it by selecting another currency from the drop-down list.

In case you cannot find your currency code, you can enter it manually. Enter the currency code according to ISO 4217.

### Date format

Each time a new record is added, the date of its addition is copied from the "Today date" block. Therefore, if you want to change the format of the date that will be displayed on the "Transactions" sheet, select the appropriate format in cell E25 via `Format` &rarr; `Number` &rarr; `Custom date and time`.

### Account month day & start of the week

In cell E30, in the "Account month day" block, you can select the day of the month that will be considered the beginning of the month. This can be useful if, for example, you do not get paid on the first day of the month.

Right after that you can choose the first day of the week. In some countries, Sunday or even Tuesday is considered the beginning of the week.

## Setting up accounts

<img align="right" alt="Filling accounts information" src="https://user-images.githubusercontent.com/57861371/163718367-4e49a0b0-1158-46fb-8134-0ea1ed137251.gif" width=370>

To add expenses and income, you need to specify your accounts. To do this, find the "Accounts" (H2:K23) block in the "Preferences" sheet. Here, enter the name of the accounts in the first column. You can write any names, but it is desirable that they should be no longer than 17 characters and be understandable to you.

In the next column "Amounts" write the real balance of the account. All transactions will be added to this amount in the future. After filling in the balances, check the currency format. In `Format` &rarr; `Number` select the currency format that corresponds to the account. 

In the "Currency" column, specify the currency for each account. In case you cannot find your currency code in drop-down list, you can enter it manually. Enter the currency code according to ISO 4217.

The last setting is "Savings". Check the box for those accounts that are savings accounts.

## Setting up categories

To work with the sheet, you also need to specify the categories of expenses and income. You can do this on the "Preferences" sheet in the "Categories" (B2:C43) block. In the first column, specify the expense categories, and in the second column, specify the income categories, with one category in each cell.

## Setting up currency formats

Last thing to do, go to the "Main" sheet and check the format of all the cells that display currency. Select them and choose the correct currency format in `Format` &rarr; `Number`.

<p align="center">
<img width="850" alt="Changing currency format" src="https://user-images.githubusercontent.com/57861371/163721207-68661133-00f6-44c7-9dae-0c7cb3479335.gif">
</p>