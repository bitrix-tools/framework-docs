---
title: Транзакции
description: 'Как начать, подтвердить и откатить транзакцию через Bitrix\Main\DB\Connection и как работают вложенные транзакции в MySQL и PostgreSQL.'
---

Транзакция — это набор операций с базой данных, которые выполняются как единое целое: либо выполняются все операции, либо не выполняется ни одной. Транзакция гарантирует целостность данных, даже если несколько процессов работают с базой одновременно.

## Когда использовать транзакции

Используйте транзакции, когда:

-  изменение данных состоит из нескольких операций и должно выполниться целиком,

-  другие процессы не должны видеть промежуточные результаты.

## Как работать с транзакциями

{% note warning "" %}

Делайте транзакции короткими. Долгие транзакции увеличивают риск взаимных блокировок.

{% endnote %}

Используйте объект [`Bitrix\Main\DB\Connection`](../api-reference/main/db/connection/index.md). Получите его методом [`Application::getConnection()`](../api-reference/main/application/get-connection.md) — без аргумента метод возвращает соединение `default`. Внутри транзакции можно выполнять [SQL-запросы](query-execution.md) или работать с [ORM](../orm/entity-operations.md). Транзакцией управляют три метода объекта:

-  [`startTransaction()`](../api-reference/main/db/connection/start-transaction.md) — начинает новую транзакцию. Все последующие операции будут частью этой транзакции до ее завершения.

-  [`commitTransaction()`](../api-reference/main/db/connection/commit-transaction.md) — подтверждает транзакцию, применяя все изменения в базе данных. Во [вложенной транзакции](#nested) метод изменения не сохраняет.

-  [`rollbackTransaction()`](../api-reference/main/db/connection/rollback-transaction.md) — откатывает транзакцию и отменяет все изменения, сделанные в ее рамках. Во [вложенной транзакции](#nested) метод откатывает только ее изменения. В MySQL после отката вложенной транзакции метод выбрасывает `TransactionException`. Вызывайте метод в блоке `catch`.

Методы ничего не возвращают. При ошибке методы выбрасывают [исключения](../api-reference/main/exceptions/index.md#database):

-  `Bitrix\Main\DB\SqlQueryException` — база данных не выполнила запрос транзакции,

-  `Bitrix\Main\DB\TransactionException` с сообщением `Transaction was not started.` — `commitTransaction()` или `rollbackTransaction()` вызван без открытой транзакции.

После лишнего вызова `commitTransaction()` или `rollbackTransaction()` соединение не может начать новую транзакцию до конца выполнения скрипта. Каждый следующий вызов `startTransaction()` на этом соединении выбрасывает `SqlQueryException`. Поэтому закрывайте каждую транзакцию ровно одним вызовом.

Методы старого ядра `$DB->StartTransaction()`, `$DB->Commit()` и `$DB->Rollback()` управляют той же транзакцией соединения `default`. Если код смешивает их с методами `Connection`, вложенность у них общая.

Вызывайте `startTransaction()` перед блоком `try`, а `commitTransaction()` — после него. Так, если `startTransaction()` выбросит исключение, блок `catch` не попытается откатить транзакцию, которая не началась.

Если `commitTransaction()` выбросил исключение, не вызывайте для этой транзакции `rollbackTransaction()`. Транзакция уже считается завершенной, и лишний вызов выбросит `TransactionException` с сообщением `Transaction was not started.`

Методы `add()`, `update()` и `delete()` ORM-класса возвращают объект результата. Если данные не прошли проверку полей или обработчик события вернул ошибку, метод не выбрасывает исключение, а записывает ошибку в результат. Проверяйте результат методом [`isSuccess()`](../api-reference/main/result/is-success.md) и выбрасывайте исключение, например `Bitrix\Main\SystemException`, чтобы блок `catch` откатил транзакцию. Метод [`getErrorMessages()`](../api-reference/main/result/get-error-messages.md) возвращает массив текстов ошибок, их можно передать в сообщение исключения.

Ошибки SQL-запроса методы `add()`, `update()` и `delete()` не перехватывают — исключение сразу попадает в блок `catch`.

**Пример.** Код деактивирует записи таблицы `my_table` SQL-запросом и добавляет новую активную запись через ORM. `MyTable` — ваш ORM-класс таблицы `my_table`. Если одна из операций завершится ошибкой, код откатит обе:

```php
use Bitrix\Main\Application;
use Bitrix\Main\SystemException;

$db = Application::getConnection();

$db->startTransaction();

try
{
    // SQL-запрос: деактивировать все записи
    $db->queryExecute("UPDATE my_table SET ACTIVE = 'N' WHERE ACTIVE = 'Y'");

    // Изменение через ORM: добавить активную запись
    $result = MyTable::add(['ACTIVE' => 'Y']);
    if (!$result->isSuccess())
    {
        throw new SystemException(implode('; ', $result->getErrorMessages()));
    }
}
catch (\Throwable $e)
{
    $db->rollbackTransaction();
    throw $e;
}

$db->commitTransaction();
```

{% note warning "" %}

Транзакция действует только в том соединении, в котором ее начали. Если ORM-класс переопределяет соединение через [`DataManager::getConnectionName`](../api-reference/main/orm/data/data-manager/get-connection-name.md), начните транзакцию в соединении этого класса — `Application::getConnection(MyTable::getConnectionName())`. Как настроить дополнительное соединение, описано в статье [Конфигурация](configuration.md).

{% endnote %}

## Вложенные транзакции {#nested}

Транзакцию можно начать внутри другой транзакции. В этом случае:

-  `startTransaction()` внутри другой транзакции создает точку сохранения — `SAVEPOINT`,

-  `commitTransaction()` во вложенной транзакции ничего не сохраняет в базе данных — сохранение происходит при коммите внешней транзакции,

-  `rollbackTransaction()` делает частичный откат до точки сохранения.

Поведение `rollbackTransaction()` во вложенной транзакции зависит от базы данных.

| Поведение | MySQL | PostgreSQL |
|---|---|---|
| `rollbackTransaction()` во вложенной транзакции выбрасывает исключение | Да, `Bitrix\Main\DB\TransactionException` с сообщением `Nested rollbacks are unsupported.` | Нет |
| Код после `rollbackTransaction()` во вложенной функции, например `throw $e`, выполняется | Нет | Да |
| Блок `catch` основной транзакции получает исключение, если вложенная функция откатила транзакцию и выбросила исключение повторно | `TransactionException` | Исходное исключение |

Что может произойти дальше в MySQL:

-  если исключение не поймано — скрипт завершится с ошибкой, база данных откатит все изменения,

-  если вы поймали исключение и решили продолжить — изменения вложенной транзакции уже отменены, а `commitTransaction()` внешней транзакции сохранит ее остальные изменения,

-  если код, который поймал исключение, сам работает во вложенной транзакции, его `rollbackTransaction()` тоже выбросит `TransactionException`. Так исключение дойдет до основной транзакции.

{% note warning "" %}

Во вложенной функции тоже закрывайте каждый вызов `startTransaction()` ровно одним вызовом `commitTransaction()` или `rollbackTransaction()`. Иначе основная транзакция останется открытой, и ее изменения не сохранятся. Это происходит в двух случаях:

-  Вложенная функция перехватила исключение, не вызвала `rollbackTransaction()` и выбросила исключение повторно. Вызов `rollbackTransaction()` в основной транзакции откатит только изменения вложенной функции. В MySQL этот вызов еще и выбросит `TransactionException`.

-  Вложенная функция перехватила исключение и не выбросила его повторно. Вызов `commitTransaction()` в основной транзакции ничего не сохранит в базе данных.

Полный откат выполняйте в коде основной транзакции — вызовом `rollbackTransaction()` в ее блоке `catch`.

{% endnote %}

### Как обрабатывать ошибки во вложенных транзакциях

Если вложенная транзакция завершилась с ошибкой:

1. Во вложенной функции запишите исходную ошибку в лог, вызовите `rollbackTransaction()` и выбросьте исключение повторно. Записывайте ошибку до отката, потому что в MySQL `rollbackTransaction()` заменит ее другим исключением.

2. В основной транзакции откатите все изменения методом `rollbackTransaction()`.

3. Обработайте ошибку — например, сообщите пользователю или повторите операцию. Чтобы внешний код узнал об ошибке, выбросите исключение повторно.

Запишите ошибку в лог методом `writeToLog()` обработчика исключений — объект обработчика возвращает [`Application::getInstance()->getExceptionHandler()`](../api-reference/main/application/get-exception-handler.md).

Метод пишет в журнал, только если в файле `.settings.php` в секции `exception_handling` настроен журнал — в ключе `log` задан параметр `settings` или `class_name`. Подробнее — в статье [Конфигурация ядра](../framework/settings.md#exception-handling).

**Пример.** Код основной транзакции вызывает две функции со вложенными транзакциями. Если одна из функций завершится ошибкой, вложенная функция запишет исходную ошибку в лог, а код основной транзакции откатит все изменения и передаст исключение выше:

```php
use Bitrix\Main\Application;
use Bitrix\Main\DB\Connection;

// Функция обновления счетов
function updateAccounts(int $userId, Connection $db): void
{
    $db->startTransaction();

    try
    {
        // Ваш код изменения данных пользователя $userId
    }
    catch (\Throwable $e)
    {
        // Записать исходную ошибку в лог до отката. В MySQL rollbackTransaction() выбросит другое исключение
        Application::getInstance()->getExceptionHandler()->writeToLog($e);

        $db->rollbackTransaction();
        throw $e;
    }

    $db->commitTransaction();
}

// Функция обновления заказов
function updateOrders(int $userId, Connection $db): void
{
    $db->startTransaction();

    try
    {
        // Ваш код изменения данных пользователя $userId
    }
    catch (\Throwable $e)
    {
        // Записать исходную ошибку в лог до отката. В MySQL rollbackTransaction() выбросит другое исключение
        Application::getInstance()->getExceptionHandler()->writeToLog($e);

        $db->rollbackTransaction();
        throw $e;
    }

    $db->commitTransaction();
}

// Основная транзакция
$userId = 1; // ID пользователя, данные которого меняет код
$db = Application::getConnection();

$db->startTransaction();

try
{
    updateOrders($userId, $db);    // Вложенная транзакция
    updateAccounts($userId, $db);  // Вложенная транзакция
}
catch (\Throwable $e)
{
    $db->rollbackTransaction();  // Откатить все изменения

    // Обработайте ошибку — повторите операцию или сообщите пользователю
    throw $e;
}

$db->commitTransaction();
```

Если любая из функций выбросит исключение, в базе данных не останется изменений ни одной из них. В MySQL блок `catch` основной транзакции получит `TransactionException` с сообщением `Nested rollbacks are unsupported.`, в PostgreSQL — исходное исключение.

## Связанные материалы

-  [Конфигурация](configuration.md)
-  [Выполнение запросов](query-execution.md)
-  [Отладка запросов](sql-tracker.md)
-  [Операции с сущностями и события](../orm/entity-operations.md)
-  [Как писать код, совместимый с PostgreSQL](postgresql/compatible-code.md)
-  [Connection::startTransaction](../api-reference/main/db/connection/start-transaction.md)
-  [Connection::commitTransaction](../api-reference/main/db/connection/commit-transaction.md)
-  [Connection::rollbackTransaction](../api-reference/main/db/connection/rollback-transaction.md)
