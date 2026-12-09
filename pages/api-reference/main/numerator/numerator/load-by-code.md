---
title: Загрузить нумератор по коду Numerator::loadByCode
description: Статический метод Numerator::loadByCode загружает нумератор по символьному коду из конфигурации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::loadByCode` загружает нумератор по символьному коду — параметру `code` из конфигурации. Метод находит идентификатор нумератора по коду и загружает его методом [load](load.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public static function loadByCode($code, $source = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает символьный код нумератора |
| source | `mixed` | Задает контекст для генераторов или объект [Hashable](../hashable/index.md) для выбора счетчика, как второй параметр метода [load](load.md). По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает объект нумератора или `null`, если:

- код пустой,
- нумератора с таким кодом нет,
- сохраненные настройки не прошли проверку генераторов.

## Примеры

**Пример.** Код загружает нумератор с кодом `vendor_module_doc` и выдает номер. Нумератор создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    echo $numerator->getNext();
}
```

Для нового нумератора код выведет `DOC-00001`.

## Смотрите также

- [Numerator::load](load.md)
- [NumeratorTable::getIdByCode](../model/numerator-table/get-id-by-code.md)
- [Получить по символьному коду](../../../../advanced/numerator.md#load-by-code)
