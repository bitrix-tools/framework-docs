---
title: Задать идентификатор модуля Config::setModuleId
description: Метод Config::setModuleId записывает идентификатор модуля в конфигурацию обратного вызова, сбрасывает вычисленный идентификатор и бросает ArgumentException при пустом значении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setModuleId` записывает идентификатор модуля, к которому относится письмо. Пустое значение метод не принимает и бросает `ArgumentException`.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function setModuleId($moduleId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| moduleId\* | `string` | Идентификатор модуля, например `sender` |

## Возвращаемое значение

Метод возвращает объект `Config`, поэтому вызов можно продолжить другим методом.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Значение пустое по проверке `empty` |

## Особенности

Метод сбрасывает вычисленный идентификатор обратного вызова, который сохранил [getId](get-id.md). Следующий вызов `getId` собирает идентификатор заново с новым модулем.

## Примеры

**Пример.** Код задает модуль, выводит его, затем передает пустое значение и выводит сообщение исключения:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
$config->setModuleId('sender');
echo $config->getModuleId() . PHP_EOL;

try
{
    $config->setModuleId('');
}
catch (ArgumentException $exception)
{
    echo $exception->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
sender
Parameters `$moduleId` required.
```

## Смотрите также

- [Config::getModuleId](get-module-id.md)
- [Config::getId](get-id.md)
