---
title: Получить нумераторы по типу NumeratorTable::getNumeratorList
description: Статический метод NumeratorTable::getNumeratorList возвращает записи нумераторов заданного типа или всех типов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NumeratorTable::getNumeratorList` возвращает записи нумераторов заданного типа. Метод [Numerator::getListByType](../../numerator/get-list-by-type.md) вызывает его и подставляет тип `DEFAULT`, если тип не передан.

Сигнатура метода в классе `Bitrix\Main\Numerator\Model\NumeratorTable`:

```php
public static function getNumeratorList($type, $sort)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| type\* | `string` | Задает тип нумераторов. Значение `ALL` возвращает нумераторы всех типов |
| sort\* | `array\|null` | Задает сортировку в формате ключа `order` метода `getList`, например `['ID' => 'DESC']`. Значение `null` оставляет порядок базы данных |

## Возвращаемое значение

Метод возвращает массив записей. Каждая запись содержит все [поля](index.md#fields) нумератора и копии пяти полей с ключами в нижнем регистре:

| Ключ | Копия поля |
| --- | --- |
| `id` | `ID` |
| `name` | `NAME` |
| `template` | `TEMPLATE` |
| `type` | `TYPE` |
| `code` | `CODE` |

Если нумераторов нет, метод возвращает пустой массив.

## Примеры

**Пример.** Код выводит нумераторы типа `VENDOR_MODULE_DOC`, новые первыми:

```php
<?php
use Bitrix\Main\Numerator\Model\NumeratorTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (NumeratorTable::getNumeratorList('VENDOR_MODULE_DOC', ['ID' => 'DESC']) as $numerator)
{
    echo $numerator['id'] . ' ' . $numerator['name'] . ' ' . $numerator['template'] . PHP_EOL;
}
```

## Смотрите также

- [Numerator::getListByType](../../numerator/get-list-by-type.md)
- [NumeratorTable::getIdByCode](get-id-by-code.md)
