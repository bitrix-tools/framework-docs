---
title: Включить резерв памяти ExceptionHandler::setOverflowMemoryCatching
description: Метод ExceptionHandler::setOverflowMemoryCatching включает резерв памяти, который обработчик освобождает при фатальной ошибке. Резерв помогает записать в журнал ошибку нехватки памяти.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::setOverflowMemoryCatching` включает резерв памяти для обработки ошибки нехватки памяти. Когда скрипт превышает `memory_limit`, обработчику может не хватить памяти, чтобы записать ошибку в журнал. Резерв освобождает место для этой записи.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function setOverflowMemoryCatching($catchOverflowMemory)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| catchOverflowMemory\* | `bool` | Включает резерв памяти, если равен `true`. По умолчанию резерв выключен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод только запоминает значение. Метод [initialize](initialize.md) создает резерв — строку из 65 536 байт. При фатальной ошибке метод [handleFatalError](handle-fatal-error.md) первым делом освобождает резерв, а затем обрабатывает ошибку. Вызывайте метод до `initialize`. Если вызвать его после, резерва не будет.

Ядро не вызывает метод у обработчика приложения. В секции `exception_handling` файла `.settings.php` нет параметра для резерва памяти.

## Примеры

**Пример.** Код включает резерв у отдельного обработчика, регистрирует его и сравнивает расход памяти до и после [initialize](initialize.md). Блок `finally` возвращает обработчики ядра, `error_reporting` и настройку `assert`:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandler;
use Bitrix\Main\Diag\ExceptionHandlerOutput;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$handler = new ExceptionHandler();
$handler->setOverflowMemoryCatching(true);

$errorReporting = error_reporting();
$assertActive = assert_options(ASSERT_ACTIVE);
$memoryBefore = memory_get_usage();

$handler->initialize(
    function ()
    {
        return new ExceptionHandlerOutput();
    }
);

try
{
    echo memory_get_usage() - $memoryBefore >= 65536 ? 'Memory reserved' : 'No reserve';
}
finally
{
    restore_error_handler();
    restore_exception_handler();
    error_reporting($errorReporting);
    assert_options(ASSERT_ACTIVE, $assertActive);
}
```

Код выведет `Memory reserved`.

## Смотрите также

- [ExceptionHandler::initialize](initialize.md)
- [ExceptionHandler::handleFatalError](handle-fatal-error.md)
