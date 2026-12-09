---
title: Получить нумераторы типа Numerator::getListByType
description: Статический метод Numerator::getListByType возвращает поля всех нумераторов заданного типа с необязательной сортировкой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::getListByType` возвращает поля всех нумераторов заданного типа. Метод возвращает массивы, а не объекты. Чтобы выдать номер, загрузите нумератор по идентификатору методом [load](load.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public static function getListByType($type = null, $sort = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| type | `string` | Задает тип нумератора. Значение `ALL` или константа `Numerator::NUMERATOR_ALL_GENERATORS_TYPE` выбирает нумераторы всех типов. По умолчанию — `null`, метод выбирает тип `DEFAULT` |
| sort | `array` | Задает сортировку в формате ORM, например `['ID' => 'DESC']`. По умолчанию — `null`, порядок не задан |

## Возвращаемое значение

Метод возвращает массив нумераторов. Если нумераторов нет, массив пустой. Каждый элемент содержит поля ORM-класса [NumeratorTable](../model/numerator-table/index.md) в верхнем регистре и копии полей в нижнем регистре.

#|
|| Ключ | Описание ||
|| id<br>`string` | Идентификатор нумератора ||
|| name<br>`string` | Название ||
|| template<br>`string` | Шаблон номера ||
|| type<br>`string` | Тип нумератора ||
|| code<br>`string|null` | Символьный код или `null` ||
|#

## Примеры

**Пример.** Код выводит идентификаторы и названия нумераторов типа `VENDOR_MODULE_DOC`, новые первыми:

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerators = Numerator::getListByType('VENDOR_MODULE_DOC', ['ID' => 'DESC']);
foreach ($numerators as $fields)
{
    echo $fields['id'] . ' ' . $fields['name'] . PHP_EOL;
}
```

## Смотрите также

- [Numerator::getOneByType](get-one-by-type.md)
- [NumeratorTable::getNumeratorList](../model/numerator-table/get-numerator-list.md)
