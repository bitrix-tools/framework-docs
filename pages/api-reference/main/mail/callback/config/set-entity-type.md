---
title: Задать тип объекта Config::setEntityType
description: Метод Config::setEntityType записывает тип объекта в конфигурацию обратного вызова, пустое значение сохраняет как null и сбрасывает вычисленный идентификатор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setEntityType` записывает тип объекта, к которому относится письмо. Тип уточняет объект внутри модуля, например получателя рассылки.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function setEntityType($entityType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entityType | `string` | Тип объекта, например `rcpt`. Пустое значение метод сохраняет как `null` |

## Возвращаемое значение

Метод возвращает объект `Config`, поэтому вызов можно продолжить другим методом.

## Особенности

Пустое значение метод сохраняет как `null`, поэтому тип можно снять повторным вызовом с пустой строкой.

Метод сбрасывает вычисленный идентификатор обратного вызова, который сохранил [getId](get-id.md). Следующий вызов `getId` собирает идентификатор заново с новым типом.

## Примеры

**Пример.** Код задает тип, выводит его, затем снимает значение пустой строкой и проверяет результат:

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
$config->setEntityType('demo_letter');
echo $config->getEntityType() . PHP_EOL;

$config->setEntityType('');
var_dump($config->getEntityType());
```

Код выведет:

```text
demo_letter
NULL
```

## Смотрите также

- [Config::getEntityType](get-entity-type.md)
- [Config::getId](get-id.md)
