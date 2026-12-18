---
title: Задать реакцию на assert ExceptionHandler::setAssertionThrowsException
description: Метод ExceptionHandler::setAssertionThrowsException задает, выбрасывает ли обработчик исключение ErrorException при неудачной проверке assert или пишет ее в журнал ошибок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::setAssertionThrowsException` задает, что делает метод [handleAssertion](handle-assertion.md) с неудачной проверкой `assert` — выбрасывает исключение или пишет запись в журнал ошибок. Ядро вызывает метод со значением параметра `assertion_throws_exception` секции `exception_handling` файла `.settings.php`, если это логическое значение.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function setAssertionThrowsException($assertionThrowsException)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| assertionThrowsException\* | `bool` | Задает реакцию на неудачную проверку. Если `true`, обработчик выбрасывает исключение `\ErrorException`. Если `false`, пишет запись с типом `ASSERTION` в журнал ошибок. По умолчанию — `true` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод [initialize](initialize.md) передает проверки `assert` в [handleAssertion](handle-assertion.md) только в режиме отладки. Без режима отладки он выключает проверки, и параметр не действует.

## Примеры

**Пример.** Код выключает исключение у отдельного обработчика с журналом в памяти и передает ему неудачную проверку:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandler;
use Bitrix\Main\Diag\ExceptionHandlerLog;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMemoryLog extends ExceptionHandlerLog
{
    public array $records = [];

    public function initialize(array $options)
    {
    }

    public function write($exception, $logType)
    {
        $this->records[] = static::logTypeToString($logType) . ': ' . $exception->getMessage();
    }
}

$log = new DemoMemoryLog();
$handler = new ExceptionHandler();
$handler->setHandlerLog($log);
$handler->setAssertionThrowsException(false);

$handler->handleAssertion('/local/modules/vendor.units/lib/import.php', 30, 'Rate must be positive');

echo implode("\n", $log->records);
```

Код выведет `ASSERTION: Rate must be positive`.

## Смотрите также

- [ExceptionHandler::handleAssertion](handle-assertion.md)
- [ExceptionHandler::setAssertionErrorType](set-assertion-error-type.md)
