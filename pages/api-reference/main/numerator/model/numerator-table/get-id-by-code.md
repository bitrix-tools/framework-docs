---
title: Получить идентификатор нумератора по коду NumeratorTable::getIdByCode
description: Статический метод NumeratorTable::getIdByCode возвращает идентификатор нумератора по символьному коду или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NumeratorTable::getIdByCode` возвращает идентификатор нумератора по символьному коду. Метод [Numerator::loadByCode](../../numerator/load-by-code.md) находит им нумератор перед загрузкой.

Сигнатура метода в классе `Bitrix\Main\Numerator\Model\NumeratorTable`:

```php
public static function getIdByCode($code): ?int
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает символьный код нумератора. Метод приводит значение к строке |

## Возвращаемое значение

Метод возвращает идентификатор нумератора типа `int`. Если нумератора с таким кодом нет или код пустой, метод возвращает `null`.

## Примеры

**Пример.** Код получает идентификатор нумератора с кодом `vendor_module_doc`. Нумератор создан в примере на странице [Numerator](../../numerator/index.md):

```php
<?php
use Bitrix\Main\Numerator\Model\NumeratorTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$id = NumeratorTable::getIdByCode('vendor_module_doc');

echo $id === null ? 'Нумератор не найден' : 'ID нумератора: ' . $id;
```

## Смотрите также

- [Numerator::loadByCode](../../numerator/load-by-code.md)
- [NumeratorTable::loadSettings](load-settings.md)
