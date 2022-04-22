*Read this in other languages: [русский](https://github.com/pavelmakis/telexpense/wiki/%D0%91%D1%8B%D1%81%D1%82%D1%80%D0%BE%D0%B5-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BD%D0%BE%D0%B2%D1%8B%D1%85-%D1%82%D1%80%D0%B0%D0%BD%D0%B7%D0%B0%D0%BA%D1%86%D0%B8%D0%B9)*

There is another way to add new expense and income records to the "Transactions" sheet. It is more convenient when working with the bot from your computer and allows you to add an expense, income or transfer in one message, without selecting categories and accounts.

The following commands have similar functionality, but add records of different types:
* **/addinc** — add a new income 
* **/addexp** — add a new expense
* **/addtran** — add a new transfer

You can find these commands on the bot menu button. If you call these commands without any additional information, the bot will send a message with instructions on how to use these commands.

<p align="center">
<img width="600" alt="addexp command usage" src="https://user-images.githubusercontent.com/57861371/164717901-e8d7da84-6e6c-43f2-96d3-ae1755819c4d.png">
</p>

## Adding expenses and income

To use the **/addexp** and **/addinc** commands, you need to specify at least two parameters — the transaction amount and its category. After you send a command with parameters, the bot will check if you wrote the amount of the transaction correctly, check the category and the account. The description of the transaction is entered into the sheet without change.

If an error is found, the bot will report the parameter where it found the first error:

<p align="center">
<img width="600" alt="addexp command error message" src="https://user-images.githubusercontent.com/57861371/164754300-8db06876-135d-4bc3-8b4d-0dd5fd4184df.png">
</p>

## Adding transfers

Adding a transfer is slightly different from adding expenses and income. In this case, you do not need to specify a category, but you do need to specify two accounts. 

<p align="center">
<img width="600" alt="addtran command help message" src="https://user-images.githubusercontent.com/57861371/164754938-1f301534-4f5f-4bcc-b0b1-32b4ac6c2c21.png">
</p>

Parameters of the **/addtran** command must be specified strictly in this order: the amount charged from the first account, the account from which the money was charged, the amount that was added, the account to which it was added. You only need to specify the amount added if it differs from the amount charged. For example, were charged €200 and added $220.