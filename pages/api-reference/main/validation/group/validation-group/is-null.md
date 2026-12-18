---
title: Проверить, пустая ли группа ValidationGroup::isNull
description: Метод ValidationGroup::isNull возвращает true, если группу создали без значения или со значением null. С пустой группой сервис валидации проверяет все атрибуты.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ValidationGroup::isNull` проверяет, пустая ли группа. Группа пустая, если ее создали методом [create](create.md) без аргумента или со значением `null`.

Сигнатура метода в классе `Bitrix\Main\Validation\Group\ValidationGroup`:

```php
public function isNull(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если значение группы — `null`. Иначе метод возвращает `false`, в том числе для пустой строки.

## Особенности

С пустой группой сервис [ValidationService](../../validation-service/index.md) применяет все атрибуты и не сравнивает их группы. Подробнее — в разделе [Как сервис выбирает атрибуты по группе](index.md#attributes).

## Примеры

**Пример.** Код проверяет группу без значения и группу из пустой строки:

```php
<?php
use Bitrix\Main\Validation\Group\ValidationGroup;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(ValidationGroup::create()->isNull());
var_dump(ValidationGroup::create('')->isNull());
```

Код выведет:

```text
bool(true)
bool(false)
```

Группа из пустой строки не пустая. С ней сервис применит атрибуты без групп и атрибуты с группой `''`.

## Смотрите также

- [ValidationGroup::create](create.md)
- [ValidationGroup::isEquals](is-equals.md)
