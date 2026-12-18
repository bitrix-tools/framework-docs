---
title: Сформировать идентификатор Config::generateId
description: Статический метод Config::generateId кодирует модуль, тип и идентификатор объекта в строку base64.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Config::generateId` собирает идентификатор обратного вызова из модуля, типа и идентификатора объекта. Метод не требует объекта конфигурации.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public static function generateId($moduleId, $entityType = null, $entityId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| moduleId\* | `string` | Идентификатор модуля |
| entityType | `string` | Тип объекта. По умолчанию — `null`, тогда тип входит в строку пустым |
| entityId\* | `string`, `int` | Идентификатор записи или адрес электронной почты |

## Возвращаемое значение

Метод возвращает строку `base64`, в которой закодирована строка вида `модуль/тип/идентификатор объекта`.

## Особенности

Второй параметр необязательный, но стоит перед обязательным третьим. Чтобы не передавать тип, передайте `null` вторым аргументом, иначе значение попадет в параметр типа.

## Примеры

**Пример.** Код формирует идентификаторы с типом объекта и без него:

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Config::generateId('sender', 'demo_letter', 42) . PHP_EOL;
echo Config::generateId('sender', null, 42) . PHP_EOL;
```

Код выведет:

```text
c2VuZGVyL2RlbW9fbGV0dGVyLzQy
c2VuZGVyLy80Mg==
```

## Смотрите также

- [Config::getId](get-id.md)
- [Config::unpackId](unpack-id.md)
