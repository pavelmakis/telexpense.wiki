_Read this in other languages: [русский](https://github.com/pavelmakis/telexpense/wiki/%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-Google-%D0%A2%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D1%8B-%D0%BA-%D0%B1%D0%BE%D1%82%D1%83)_

You can connect a new table if you are using the bot for the first time. You can also change the link to an already connected table if you have already used the bot. Note that any Google Table cannot be used to work with the bot. A specific template was created for this purpose, which can be found [here](https://docs.google.com/spreadsheets/d/1lO9oTJu3CudibuQCCqk-s1t3DSuRNRoty4SLY5UvG_w).

To connect your sheet to the bot, first copy [this template](https://docs.google.com/spreadsheets/d/1lO9oTJu3CudibuQCCqk-s1t3DSuRNRoty4SLY5UvG_w) into your Google account. To do this, open the template, go to `File` &rarr; `Make copy`. Next, specify a name for the sheet that you are comfortable with and specify a location on Google Drive where your sheet will be saved.

<p align="center">
<img src="https://user-images.githubusercontent.com/57861371/163463080-db564637-7f1f-4395-bc86-2f31ceeb7bc6.gif" alt="make_copy" width=650>
</p>

In the table that opens, click `Share` button. Insert the email of the service account of the bot in the field and give specify editor role. Bot email: 
```
telexpense-bot@telexpense-bot.iam.gserviceaccount.com
```

<p align="center">
<img src="https://user-images.githubusercontent.com/57861371/163466244-6431cabe-dd65-4ecb-85ce-e8538f85e289.gif" alt="make_copy" width=650>
</p>

The final step, send in the bot chat a link to the table from your account. To do this, copy the link to your table, go to the [@telexpense_bot](https://t.me/telexpense_bot) and start it by pressing `/start`. Then press `/register`. The bot will give instructions for the steps already described above, so just send him the previously copied link.

After that, you have to wait a little while the bot is checking if he can work with this sheet. If you have done everything correctly, you will get the message `"Great! You are in!"` and you will see buttons like this:

<p align="center">
<img src="https://user-images.githubusercontent.com/57861371/163806065-a0a8148a-e68f-41eb-b2ad-8e2a0b914cee.png" alt="bot_buttons" width=650>
</p>

If you want to connect the bot to another sheet, enter the `/register` command and send a link to the new sheet.

