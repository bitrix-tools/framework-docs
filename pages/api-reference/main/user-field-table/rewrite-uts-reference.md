---
title: Переписать условие связи UserFieldTable::rewriteUtsReference
description: Метод UserFieldTable::rewriteUtsReference заменяет в ключах условия связи префикс this. на this.UTS_OBJECT., чтобы связь работала из основного ORM-класса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldTable::rewriteUtsReference` заменяет в ключах условия связи префикс `this.` на `this.UTS_OBJECT.`.

Значения пользовательских полей хранит отдельный ORM-класс, а основной класс обращается к нему через связь `UTS_OBJECT`. Тип пользовательского поля описывает связь относительно класса значений. Метод [attachFields](attach-fields.md) переписывает условие такой связи, чтобы она работала из основного класса. В коде приложения метод `rewriteUtsReference` нужен редко.

Сигнатура метода в классе `Bitrix\Main\UserFieldTable`:

```php
public static function rewriteUtsReference($referenceDesc)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| referenceDesc\* | `array` | Задает условие связи массивом, например `['=this.UF_UNIT' => 'ref.ID']` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый массив с тем же порядком условий. Вложенные массивы он обрабатывает рекурсивно.

## Особенности

- Метод меняет только ключи. Если `this.` стоит в значении, например `'=ref.ID' => 'this.UF_UNIT'`, условие останется прежним.
- Если значение условия — массив, метод не меняет ключ этого условия. Например, условие `'=this.UF_UNIT' => ['?i', 5]` останется прежним. Вместо массива передайте объект `SqlExpression`.
- Условие в виде объекта, который создает метод [Join::on](../orm/query/join/on.md), не подходит. Для такого условия метод вернет пустой массив без ошибки.

## Примеры

**Пример.** Код переписывает условие связи по полю `UF_UNIT`:

```php
<?php
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$reference = UserFieldTable::rewriteUtsReference(['=this.UF_UNIT' => 'ref.ID']);

echo key($reference) . ' => ' . current($reference);
```

Код выведет `=this.UTS_OBJECT.UF_UNIT => ref.ID`.

## Смотрите также

- [UserFieldTable::attachFields](attach-fields.md)
- [Reference](../orm/fields/relations/reference/index.md)
