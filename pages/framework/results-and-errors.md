---
title: Результат работы и ошибки
description: 'Классы Result, Error и ErrorCollection: как вернуть данные и ошибки операции, проверить успешность и передать ошибки в контроллер.'
---

Операция может завершиться частично. Одни поля прошли проверку, другие нет, часть данных сохранилась. Результат такой операции возвращают вызывающему коду вместе с ошибками.

Для передачи результата обычно используют массивы или объекты данных DTO. Ошибки передают через [исключения](../api-reference/main/exceptions/index.md). У такого подхода есть особенности:

-  массивы не дают типизации и контроля содержимого,

-  исключения не передают несколько ошибок сразу, например, когда при проверке данных несколько полей неверны.

Объект результата [`\Bitrix\Main\Result`](../api-reference/main/result/index.md) хранит данные и ошибки одной операции.

## Класс \\Bitrix\\Main\\Result

Класс [`Result`](../api-reference/main/result/index.md) хранит результаты операций и ошибки. Он помогает определить, прошла ли операция успешно. Новый объект `Result` успешен, метод `isSuccess()` возвращает `true`, пока в результат не добавили ошибку.

Методы класса:

| Метод | Возвращает | Что делает |
| --- | --- | --- |
| [`setData(array $data)`](../api-reference/main/result/set-data.md) | текущий объект | Заменяет данные результата целиком. Значения верхнего уровня с объектом `SqlExpression` не сохраняет |
| [`isSuccess()`](../api-reference/main/result/is-success.md) | `bool` | Проверяет, успешна ли операция |
| [`getError()`](../api-reference/main/result/get-error.md) | `Error` или `null` | Возвращает первую ошибку |
| [`getErrors()`](../api-reference/main/result/get-errors.md) | `Error[]` | Возвращает массив ошибок |
| [`getErrorMessages()`](../api-reference/main/result/get-error-messages.md) | `string[]` | Возвращает тексты ошибок |
| [`getErrorCollection()`](../api-reference/main/result/get-error-collection.md) | `ErrorCollection` | Возвращает коллекцию ошибок результата |
| [`getData()`](../api-reference/main/result/get-data.md) | `array` | Возвращает данные результата, до вызова `setData()` возвращает пустой массив |
| [`addErrors(array $errors)`](../api-reference/main/result/add-errors.md) | текущий объект | Добавляет несколько ошибок и делает результат неуспешным, если массив не пустой |
| [`addError(Error $error)`](../api-reference/main/result/add-error.md) | текущий объект | Добавляет одну ошибку и делает результат неуспешным |

Методы `addError()` и `addErrors()` возвращают сам объект результата, поэтому вызовы можно объединять в цепочку. Метод `setData()` признак успеха не меняет.

Данные и ошибки хранятся в результате независимо. После `addError()` данные, сохраненные раньше через `setData()`, остаются доступны. Проверяйте `isSuccess()` до чтения данных, иначе код обработает неполный результат как успешный.

`Result` не перехватывает исключения. Если операция выбрасывает исключение, его обрабатывает код, который вызвал операцию, а результат заполняют по итогам обработки.

### Пример использования Result {#result-example}

**Пример.** Функция `updateUserData()` проверяет идентификатор пользователя, обновляет данные и возвращает результат.

-  Если идентификатор пользователя неверный, добавляется ошибка.

-  Если обновление не удалось, добавляется другая ошибка.

-  При успешном выполнении сохраняются обновленные данные.

```php
<?php
use Bitrix\Main\Result;
use Bitrix\Main\Error;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

// Заглушка вместо реальной записи в базу, замените ее своим вызовом
function updateUserFields(int $userId, array $fields): bool
{
    return $fields !== [];
}

function updateUserData(int $userId, array $fields): Result
{
    $result = new Result();

    if ($userId <= 0)
    {
        $result->addError(new Error('Неверный ID пользователя', 'INVALID_USER_ID'));
        return $result;
    }

    if (!updateUserFields($userId, $fields))
    {
        $result->addError(new Error('Не удалось обновить данные пользователя', 'UPDATE_FAILED'));
    }
    else
    {
        $result->setData(['UPDATED_FIELDS' => $fields]);
    }

    return $result;
}

$result = updateUserData(123, ['NAME' => 'Иван', 'LAST_NAME' => 'Иванов']);

if ($result->isSuccess())
{
    $data = $result->getData();
    echo 'Данные обновлены, поля: ' . implode(', ', array_keys($data['UPDATED_FIELDS']));
}
else
{
    echo 'Ошибки: ' . implode(', ', $result->getErrorMessages());
}

$invalidResult = updateUserData(0, []);
echo PHP_EOL . $invalidResult->getError()->getMessage();
```

Функция `updateUserFields()` в примере заменяет реальную запись. Свой вызов возвращает `true`, если данные сохранились. Код выведет `Данные обновлены, поля: NAME, LAST_NAME`, затем `Неверный ID пользователя`.

### Типизация данных

По умолчанию данные результата — обычный массив без типов. Если нужно передать большой объем данных, создайте класс-наследник результата и добавьте в него свойства с типами и методы для их чтения и записи.

Наследник получает методы `addError()`, `addErrors()`, `isSuccess()` и другие методы `Result`. Если наследник объявляет свой конструктор, вызовите в нем `parent::__construct()`, иначе коллекция ошибок не создастся и `addError()` завершится ошибкой.

**Пример.** Класс `UserUpdateResult` хранит обновленные поля и время обновления, функция `updateUserWithTypedResult()` возвращает этот класс.

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Result;
use Bitrix\Main\Error;
use Bitrix\Main\Type\DateTime;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class UserUpdateResult extends Result
{
    private array $updatedFields = [];
    private ?DateTime $timestamp = null;

    public function setUpdatedData(array $fields, DateTime $timestamp): void
    {
        $this->updatedFields = $fields;
        $this->timestamp = $timestamp;
    }

    public function getUpdatedFields(): array
    {
        return $this->updatedFields;
    }

    public function getTimestamp(): ?DateTime
    {
        return $this->timestamp;
    }
}

// Заглушка вместо реальной записи в базу, ошибки базы приходят исключением
function updateUserInDatabase(int $userId, array $fields): array
{
    if (!$fields)
    {
        throw new RuntimeException('Нет полей для обновления');
    }

    return ['ID' => $userId, ...$fields];
}

function updateUserWithTypedResult(int $userId, array $fields): UserUpdateResult
{
    $result = new UserUpdateResult();

    if ($userId <= 0)
    {
        $result->addError(new Error('Неверный ID пользователя', 'INVALID_USER_ID'));
        return $result;
    }

    try
    {
        $result->setUpdatedData(updateUserInDatabase($userId, $fields), new DateTime());
    }
    catch (Exception $e)
    {
        Application::getInstance()->getExceptionHandler()->writeToLog($e);
        $result->addError(new Error('Не удалось обновить данные пользователя', 'UPDATE_FAILED'));
    }

    return $result;
}

$typedResult = updateUserWithTypedResult(123, ['NAME' => 'Иван']);

if ($typedResult->isSuccess())
{
    echo 'Данные обновлены, поля: ' . implode(', ', array_keys($typedResult->getUpdatedFields()));
}
else
{
    echo 'Ошибки: ' . implode(', ', $typedResult->getErrorMessages());
}

$failedResult = updateUserWithTypedResult(123, []);
echo PHP_EOL . $failedResult->getError()->getCode();
```

Исключение пример записывает в журнал методом `writeToLog()` [обработчика исключений](../api-reference/main/application/get-exception-handler.md), а в `Error` передает понятный текст и код `UPDATE_FAILED`. Не передавайте в `Error` текст исключения: в исключении базы данных он содержит ответ СУБД. По той же причине не используйте для ответа клиенту `Error::createFromThrowable()`: метод берет текст исключения. Метод `writeToLog()` пишет в журнал, только если в секции `exception_handling` файла `.settings.php` задан ключ `log`. Подробнее читайте в разделе [Настройка логирования](./settings.md#exception-log).

Код выведет `Данные обновлены, поля: ID, NAME`, затем код `UPDATE_FAILED`.

## Result в контроллерах и ORM

Объекты результата возвращают и другие части Bitrix Framework. Проверку успешности и получение ошибок применяют к результатам сервисов и операций ORM.

### Передать ошибки в контроллер

Если сервис возвращает [`Result`](../api-reference/main/result/index.md), проверьте `isSuccess()` внутри действия контроллера [`Bitrix\Main\Engine\Controller`](../api-reference/main/engine/controller/index.md). При ошибке вызовите `$this->addErrors($result->getErrors())` и завершите действие через `return null`. Метод `Controller::addErrors()` добавляет ошибки результата в коллекцию контроллера. Стандартный JSON-ответ включит их в поле `errors` и получит статус `error`.

Передавайте объекты ошибок из `getErrors()`. Метод `getErrorMessages()` возвращает строки, которые не подходят для `Controller::addErrors()`.

**Пример.** Действие контроллера возвращает данные результата или передает его ошибки в ответ. Функция `updateUserData()` взята из раздела [Пример использования Result](#result-example). Вынесите ее вместе с `updateUserFields()` и строками `use` для `Result` и `Error` в отдельный файл или сервис модуля без подключения пролога и вывода на экран и подключите этот файл. Как создать контроллер и вызвать действие, описано в разделе [Настроить AJAX-контроллер](./controllers.md#http-ajax).

```php
use Bitrix\Main\Engine\ActionFilter\HttpMethod;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\CurrentUser;

final class Profile extends Controller
{
    public function configureActions(): array
    {
        return [
            'update' => [
                '+prefilters' => [
                    new HttpMethod([HttpMethod::METHOD_POST]),
                ],
            ],
        ];
    }

    public function updateAction(CurrentUser $user, array $fields): ?array
    {
        // Оставляем только поля, которые пользователь вправе менять
        $allowedFields = array_intersect_key(
            $fields,
            array_flip(['NAME', 'LAST_NAME'])
        );

        $result = updateUserData((int)$user->getId(), $allowedFields);

        if (!$result->isSuccess())
        {
            $this->addErrors($result->getErrors());

            return null;
        }

        return $result->getData();
    }
}
```

Действие меняет данные только текущего пользователя: идентификатор приходит из `CurrentUser`, а не из запроса. Стандартные фильтры контроллера проверяют авторизацию и CSRF-токен, но не права на чужие данные. Если действие принимает идентификатор пользователя из запроса, сначала проверьте, что текущий пользователь вправе менять эту запись. Как настроить фильтры, описано в статье [Пре- и постфильтры](./pre-post-filters.md#default-filters).

Пример передачи ошибок результата в действие находится в разделе [Валидация в контроллерах](./validation.md#validaciya-v-kontrollerah). Формат ответа показан в разделе [Обработать ошибки](./controllers.md#obrabotat-oshibki).

### Проверить результат операции ORM

Методы [`Bitrix\Main\ORM\Data\DataManager`](../api-reference/main/orm/data/data-manager/index.md) возвращают специализированные объекты результата.

-  `add()` возвращает `Bitrix\Main\ORM\Data\AddResult` для добавления записи.

-  `update()` возвращает `Bitrix\Main\ORM\Data\UpdateResult` для обновления записи.

-  `delete()` возвращает `Bitrix\Main\ORM\Data\DeleteResult` для удаления записи.

Классы [`AddResult`](../api-reference/main/orm/data/add-result/index.md) и [`UpdateResult`](../api-reference/main/orm/data/update-result/index.md) описаны в справочнике. Все три класса наследуют `Bitrix\Main\Result` через [`Bitrix\Main\ORM\Data\Result`](../api-reference/main/orm/data/result/index.md). Проверяйте `isSuccess()`, получайте объекты ошибок через `getErrors()` или их сообщения через `getErrorMessages()`. Ошибки ORM-результата также можно передать в контроллер через `addErrors()`.

После успешного добавления метод `AddResult::getId()` возвращает идентификатор созданной записи. Если первичный ключ составной, метод возвращает массив значений ключа.

Результат ORM отмечает, что код проверил ошибки. Для этого достаточно вызвать `isSuccess()`, `getErrors()` или `getErrorMessages()`. Методы `getError()` и `getErrorCollection()` такой отметки не ставят. Если в результате есть ошибки и ни один из этих методов не вызван, при уничтожении объекта появится предупреждение PHP `E_USER_WARNING` с текстами ошибок. Ошибки базы данных приходят исключением, а не в результате.

Примеры добавления, обновления и удаления находятся в разделе [Основные операции](../orm/entity-operations.md#basic-operations).

## Класс \\Bitrix\\Main\\Error

Класс [`Error`](../api-reference/main/error/index.md) описывает одну ошибку. Объект хранит сообщение, код и дополнительные данные. Такие объекты принимают методы `Result::addError()` и `ErrorCollection::setError()`.

Конструктор класса:

```php
public function __construct($message, $code = 0, $customData = null)
```

*Обязательные параметры обозначены \*.*

| Параметр | Тип | Описание |
| --- | --- | --- |
| `$message` \* | `string` или `Bitrix\Main\Localization\LocalizableMessageInterface` | Текст ошибки для пользователя |
| `$code` | `int` или `string` | Код ошибки, по умолчанию `0` |
| `$customData` | любой тип | Дополнительные данные ошибки, по умолчанию `null` |

Методы класса:

| Метод | Возвращает | Что делает |
| --- | --- | --- |
| [`getMessage()`](../api-reference/main/error/get-message.md) | `string` | Возвращает текст ошибки |
| [`getCode()`](../api-reference/main/error/get-code.md) | `int` или `string` | Возвращает код ошибки |
| [`getCustomData()`](../api-reference/main/error/get-custom-data.md) | любой тип | Возвращает дополнительные данные |

Код ошибки — короткий идентификатор, например `UPDATE_FAILED`. Вызывающий код различает ошибки по коду и не разбирает текст сообщения.

Класс `Error` реализует `JsonSerializable`. При кодировании в JSON объект отдает сообщение, код и дополнительные данные. Не передавайте в `customData` сведения, которые нельзя показывать клиенту.

## Класс \\Bitrix\\Main\\ErrorCollection

Класс [`ErrorCollection`](../api-reference/main/error-collection/index.md) хранит ошибки и ищет их по коду. Объект `Result` создает коллекцию в конструкторе, метод `getErrorCollection()` возвращает готовую коллекцию.

Методы класса:

| Метод | Возвращает | Что делает |
| --- | --- | --- |
| [`add(array $errors)`](../api-reference/main/error-collection/add.md) | ничего не возвращает | Добавляет несколько ошибок |
| [`getErrorByCode($code)`](../api-reference/main/error-collection/get-error-by-code.md) | `Error` или `null` | Возвращает первую ошибку с указанным кодом или `null`, если ошибки нет. Сравнивает код строго: `'10'` и `10` — разные коды |
| [`setError(Error $error, $offset = null)`](../api-reference/main/error-collection/set-error.md) | ничего не возвращает | Добавляет одну ошибку. Без `$offset` ставит ее в конец коллекции, а если ключ `$offset` уже занят, заменяет ошибку |

Коллекцию из результата используйте для чтения и поиска. Ошибка, добавленная прямо в коллекцию, не меняет `isSuccess()`, результат останется успешным. Чтобы результат стал неуспешным, добавляйте ошибки методами `addError()` или `addErrors()`.

Коллекцию можно перебрать в `foreach` и получить объекты `Error`. Метод `toArray()`, унаследованный от класса `Bitrix\Main\Type\Dictionary`, возвращает массив ошибок. Метод `isEmpty()` того же класса показывает, пуста ли коллекция, а функция `count($errorCollection)` возвращает число ошибок.

Коллекцию можно создать сразу с ошибками: `new ErrorCollection([new Error('Текст', 'CODE')])`.

### Пример работы с ErrorCollection

**Пример.** В коллекцию добавлены три ошибки. Затем код находит ошибку по коду и выводит все ошибки.

```php
<?php
use Bitrix\Main\ErrorCollection;
use Bitrix\Main\Error;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$errorCollection = new ErrorCollection();

// Добавляем ошибки
$errorCollection->add([
    new Error('Первая ошибка', 'ERROR_1'),
    new Error('Вторая ошибка', 'ERROR_2')
]);

// Добавляем ошибку по одной
$errorCollection->setError(new Error('Третья ошибка', 'ERROR_3'));

// Получаем ошибку по коду
$error = $errorCollection->getErrorByCode('ERROR_2');
if ($error !== null)
{
    echo 'Найдена ошибка: ' . $error->getMessage() . PHP_EOL;
}

// Перебираем ошибки
foreach ($errorCollection as $error)
{
    echo 'Код: ' . $error->getCode() . ', Сообщение: ' . $error->getMessage() . PHP_EOL;
}
```

Код выведет `Найдена ошибка: Вторая ошибка`, затем строки с кодом и сообщением каждой ошибки, например `Код: ERROR_1, Сообщение: Первая ошибка`.

## Практические рекомендации

-  Проверяйте `isSuccess()` перед получением данных.

-  Используйте коды ошибок, чтобы вызывающий код различал ошибки.

-  Группируйте ошибки в [`ErrorCollection`](../api-reference/main/error-collection/index.md) и передавайте в контроллер массивом: `$this->addErrors($errorCollection->toArray())`.

-  Записывайте технические подробности исключений в журнал, а в `Error` передавайте понятный текст и короткий код.
