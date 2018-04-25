## Начать добывать монеты Ljcoin очень просто: 

- Скачиваете последнюю версию кошелька для Windows здесь: https://github.com/merecoin/ljcoin/releases -> копируете его в любую папку (установка не требуется) или на рабочий стол и запускаете. 
- В открывшемся окне выбираете "Помощь" и далее -> "Окно отладки"

![Bitcoin Genesis Окно отладки](https://github.com/bitcoingenesis/img/blob/master/ru/ru_2_debagwindow.png?raw=true)

Переходите на вкладку "Консоль", вводите:

`setgenerate true 1`

жмете Ввод(Enter)

![Bitcoin Genesis Окно отладки](https://raw.githubusercontent.com/bitcoingenesis/img/master/ru/ru_3_setgenerate.png)

Всё. Кошелек Ljcoin начал генерировать для вас монеты. Вы можете проверить это, введя команду:

`getgenerate`

![Bitcoin Genesis Окно отладки](https://raw.githubusercontent.com/bitcoingenesis/img/master/ru/ru_4_getgenerate.png)

Если вы видите ответ "true" - значит всё правильно.