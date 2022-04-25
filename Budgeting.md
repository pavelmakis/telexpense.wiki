*Read this in other languages: [русский](https://github.com/pavelmakis/telexpense/wiki/%D0%92%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B1%D1%8E%D0%B4%D0%B6%D0%B5%D1%82%D0%B0)*

The bot Google Sheet template allows you to keep track of the budget. There is a separate sheet "Budget" for this.

## Initial setup

To start using the budget sheet, copy the expense and income categories from the Preferences sheet and paste them into the appropriate fields on the sheet. After adding categories to the sheet, delete the empty lines.

Important: Make sure that in the *Actual* column the formula works in every cell. To do this, select the cell in the *Actual* column opposite the first category. Then drag the blue square up to the last category in the list.

<p align="center">
<img width="550" alt="Budget initial setup" src="https://user-images.githubusercontent.com/57861371/165166629-d186f8dd-eefc-4619-92ef-7511d946af51.gif">
</p>

Now you can track your budget. In the *Plan* column, write your planned expenses and income for each category. The *Actual* column will show the actual amount for the month written at the top. The *Diff* column will show the difference between the planned amount and the actual amount.

## Adding a new month

If you want to add a new month for budget accounting, it is recommended to perform the steps in this order to avoid breaking the conditional formatting.

  * Select the last three empty columns
  * Right-click on the column headers and choose "Insert 3 columns right"
  * Copy the three columns with the previous month's data and paste the values into the new columns
  * Change the month to the new one in Month YYYY format

<p align="center">
<img width="700" alt="Adding new month" src="https://user-images.githubusercontent.com/57861371/165171435-91711b12-d810-4ee0-a528-2a70e36e9e34.gif">
</p>