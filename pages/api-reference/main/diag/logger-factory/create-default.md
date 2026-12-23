---
title: Создать логгер по умолчанию LoggerFactory::createDefault
description: Метод LoggerFactory::createDefault создает логгер, который пишет в файл из константы LOG_FILENAME. Без константы метод возвращает пустой логгер или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LoggerFactory::createDefault` создает логгер, который пишет в файл из константы `LOG_FILENAME`. Функция `AddMessage2Log` получает логгер через этот метод.

Сигнатура метода в классе `Bitrix\Main\Diag\LoggerFactory`:

```php
public function createDefault(bool $showArgs = false): ?LoggerInterface
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| showArgs | `bool` | Задает, выводить ли значения аргументов функций в стеке вызовов. Метод передает значение в конструктор форматтера [LogFormatter](../log-formatter/construct.md). По умолчанию — `false`, тогда форматтер выводит только типы аргументов |

## Возвращаемое значение

Метод возвращает объект с интерфейсом `Psr\Log\LoggerInterface` или `null`.

| Условие | Результат |
| --- | --- |
| Константа `LOG_FILENAME` задана, в секции `loggers` есть логгер `main.Default` | Логгер `main.Default` из настроек |
| Константа `LOG_FILENAME` задана, логгера `main.Default` в настройках нет | Объект [FileLogger](../file-logger/index.md) |
| Константы `LOG_FILENAME` нет или она пустая, фабрику создали с `alwaysReturnLogger` = `true` | `Psr\Log\NullLogger` |
| Константы `LOG_FILENAME` нет или она пустая, фабрику создали с `alwaysReturnLogger` = `false` | `null` |

## Особенности

- Метод создает `FileLogger` с максимальным размером `0`, поэтому логгер по умолчанию не ограничивает размер файла.
- Логгер `main.Default` с ключом `constructor` получает два аргумента — имя файла из `LOG_FILENAME` и значение `showArgs`.
- Метод не проверяет, включен ли логгер `main.Default` в реестре [LoggerRegistry](../logger-registry/index.md).

## Примеры

**Пример.** Код задает константу `LOG_FILENAME` с временным файлом, пишет сообщение и выводит файл. Блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\LoggerFactory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

define('LOG_FILENAME', sys_get_temp_dir() . '/demo_api_default.log');

try
{
    $logger = (new LoggerFactory(configuration: []))->createDefault();
    echo get_class($logger) . "\n";

    $logger->notice("Unit {code} added{delimiter}\n", ['code' => 'kg']);

    echo file_get_contents(LOG_FILENAME);
}
finally
{
    if (file_exists(LOG_FILENAME))
    {
        unlink(LOG_FILENAME);
    }
}
```

Код выведет:

```text
Bitrix\Main\Diag\FileLogger
Unit kg added----------
```

Форматтер `LogFormatter` заменяет метку `{delimiter}` строкой из десяти дефисов.

## Смотрите также

- [LoggerFactory::createById](create-by-id.md)
- [FileLogger и другие наследники Logger](../logger/index.md#implementations)
