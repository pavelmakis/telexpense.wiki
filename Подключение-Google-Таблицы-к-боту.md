_Read this in other languages: [english](https://github.com/pavelmakis/telexpense/wiki/Connecting-Google-Sheet-to-bot)_

Вы можете подключить к боту как новую таблицу, если используете его впервые, так и изменить ссылку на уже подключенную таблицу, если вы пользовались ботом ранее. Обратите внимание, что не каждая таблица может быть использована для работы с ботом. Для этой задачи был создан [специальный шаблон](https://docs.google.com/spreadsheets/d/1lO9oTJu3CudibuQCCqk-s1t3DSuRNRoty4SLY5UvG_w).

Чтобы подключить к боту свою таблицу, для начала скопируйте [этот шаблон](https://docs.google.com/spreadsheets/d/1lO9oTJu3CudibuQCCqk-s1t3DSuRNRoty4SLY5UvG_w) в свой Google аккаунт. Чтобы это сделать, откройте шаблон, перейдите в `Файл` &rarr; `Создать копию`. Далее укажите имя новой таблицы и ее расположение на вашем Google Диске.

<p align="center">
<img src="https://user-images.githubusercontent.com/57861371/163463080-db564637-7f1f-4395-bc86-2f31ceeb7bc6.gif" alt="make_copy" width=650>
</p>

В открывшееся таблице нажмите кнопку `Настройки Доступа`. Вставьте адрес электронной почты сервисного аккаунта бота в поле и проверьте наличие роли редактора. Почта бота (скопируйте):
```
telexpense-bot@telexpense-bot.iam.gserviceaccount.com
```

<p align="center">
<img src="https://user-images.githubusercontent.com/57861371/163466244-6431cabe-dd65-4ecb-85ce-e8538f85e289.gif" alt="make_copy" width=650>
</p>

Последний шаг, отправьте в чат с ботом ссылку на таблицу из вашего аккаунта Google. Для этого скопируйте ссылку на таблицу, перейдите в [@telexpense_bot](https://t.me/telexpense_bot) и нажмите кнопку `/start`. Затем нажмите кнопку `/register`. Бот выдаст инструкцию, с которой вы уже ознакомились выше, поэтому просто отправьте ему ранее скопированную ссылку.

После этого нужно немного подождать пока бот проверяет правильность таблицы. Если вы все сделали правильно, вы получите сообщение `Great! You are in!` и увидите такие кнопки:

<p align="center">
<img src="https://user-images.githubusercontent.com/57861371/163806065-a0a8148a-e68f-41eb-b2ad-8e2a0b914cee.png" alt="bot_buttons" width=650>
</p>

Если вы хотите подключить бота к другой таблице, введите команду `/register` и отправьте ссылку на новую таблицу.