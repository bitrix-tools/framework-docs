---
title: Получить значения полей объектов Collection::collectValues
description: Метод Collection::collectValues возвращает значения полей всех объектов коллекции массивом с ключами элементов коллекции.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::collectValues` возвращает значения полей всех объектов коллекции массивом. Для каждого объекта он вызывает [EntityObject::collectValues](../entity-object/collect-values.md) с теми же аргументами.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function collectValues(
    int $valuesType = Values::ALL,
    int $fieldsMask = FieldTypeMask::ALL,
    bool $recursive = false
): array
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| valuesType | `int` | Задает, какие значения брать. Константы класса `Bitrix\Main\ORM\Objectify\Values`. `ACTUAL` — значения из базы данных, `CURRENT` — измененные значения, `ALL` — измененные поверх значений из базы. По умолчанию — `Values::ALL` |
| fieldsMask | `int` | Задает типы полей — маску из констант класса `Bitrix\Main\ORM\Fields\FieldTypeMask`, например `FieldTypeMask::SCALAR`. По умолчанию — `FieldTypeMask::ALL`, все поля |
| recursive | `bool` | Превращает в массивы и значения полей-связей, если `true`. Иначе значение поля-связи остается объектом или коллекцией. По умолчанию — `false` |

## Возвращаемое значение

Метод возвращает массив. Ключ — ключ элемента коллекции, то есть значение первичного ключа в JSON, например `"en"` в кавычках. Формат ключей — в разделе [Ключи элементов](index.md#element-keys).

Значение — массив значений полей объекта. В массив попадают только загруженные или заданные поля.

## Примеры

**Пример.** Код создает коллекцию языков, загружает названия и выводит значения полей:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);
$languages->fill(['NAME']);

echo json_encode($languages->collectValues());
```

Код выведет `{"\"en\"":{"LID":"en","NAME":"English"},"\"ru\"":{"LID":"ru","NAME":"Russian"}}`.

## Смотрите также

- [EntityObject::collectValues](../entity-object/collect-values.md)
- [Collection::getAll](get-all.md)
