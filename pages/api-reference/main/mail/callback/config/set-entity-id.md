---
title: Задать идентификатор объекта Config::setEntityId
description: Метод Config::setEntityId записывает идентификатор объекта в конфигурацию обратного вызова, сбрасывает вычисленный идентификатор и бросает ArgumentException при пустом значении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setEntityId` записывает идентификатор объекта, к которому относится письмо. Пустое значение метод не принимает и бросает `ArgumentException`.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function setEntityId($entityId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entityId\* | `string` | Идентификатор записи или адрес электронной почты, например `42` |

## Возвращаемое значение

Метод возвращает объект `Config`, поэтому вызов можно продолжить другим методом.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Значение пустое по проверке `empty` |

## Особенности

Метод сбрасывает вычисленный идентификатор обратного вызова, который сохранил [getId](get-id.md). Следующий вызов `getId` собирает идентификатор заново с новым объектом.

## Примеры

**Пример.** Код задает идентификатор, выводит его, затем передает пустое значение и выводит сообщение исключения:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
$config->setEntityId('42');
echo $config->getEntityId() . PHP_EOL;

try
{
    $config->setEntityId('');
}
catch (ArgumentException $exception)
{
    echo $exception->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
42
Parameters `$entityId` required.
```

## Смотрите также

- [Config::getEntityId](get-entity-id.md)
- [Config::getId](get-id.md)
