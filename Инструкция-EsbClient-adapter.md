Адаптер дает возможность отправлять HTTP(post) запросы на Esb сервер.
Доступны следующие методы:

- Поиск клиента 

`EsbClient.findClient(id_num, client_type)`

- Получить профиль клиента 

`EsbClient.getClient(clientId)`

- Поиск счета 

`EsbClient.findAccount(num, client_id)`

- Получить остаток по счету 

`EsbClient.getAccountSaldo(account_id)`

- Выписка по счету за период 

`EsbClient.getAccountStatementByPeriod(account_id, date_beg, date_end)`

- Выписка по счету по лимиту 

`EsbClient.getAccountStatementByLimit(account_id, limit)`

- Поиск Партнера/Агента

`EsbClient.findAgent(id_num, reg_num)`

- получить ID Клиента Партнера/Агента 

`EsbClient.getAgent(agent_id)`

- Перечень дат на которые имеются документы в выписке по счету 

`EsbClient.getAccountCalendar(account_id, date_month, date_year)`

- Ввод электронных денег 

`EsbClient.addTransfer(agent_id, account_id, client_id, amount, tpay_document_id, target)`

- Вывод электронных денег 

`EsbClient.removeTransfer(agent_id, account_id, client_id, amount, tpay_document_id, target)`

- Ввод электронных денег 

`EsbClient.addTransferCard(agent_id, client_id, amount, tpay_document_id, target, agent_id_provider)`

- Вывод электронных денег 

`EsbClient.removeTransferCard(amount, tpay_document_id, target, agent_id_provider)`

- Получить статус перевода 

`EsbClient.getStatus(document_id)`

- Исполнение перевода 

`EsbClient.executeTransfer(document_id)`