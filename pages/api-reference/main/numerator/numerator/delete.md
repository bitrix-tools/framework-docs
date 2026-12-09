---
title: Удалить нумератор Numerator::delete
description: Статический метод Numerator::delete удаляет нумератор и все его счетчики.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::delete` удаляет нумератор и все его счетчики.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public static function delete($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Задает идентификатор нумератора |

## Возвращаемое значение

- `Bitrix\Main\ORM\Data\DeleteResult` — результат удаления. Для несуществующего идентификатора результат успешный.
- `Bitrix\Main\Result` с ошибкой `Numerator id is required` — если идентификатор пустой или `0`.

## Примеры

**Пример.** Код удаляет нумератор с кодом `vendor_module_doc`. Нумератор создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Model\NumeratorTable;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numeratorId = NumeratorTable::getIdByCode('vendor_module_doc');
if ($numeratorId !== null)
{
    $result = Numerator::delete($numeratorId);
    echo $result->isSuccess() ? 'OK' : implode(', ', $result->getErrorMessages());
}
```

Код выведет `OK`.

## Смотрите также

- [Numerator::update](update.md)
- [NumeratorTable::getIdByCode](../model/numerator-table/get-id-by-code.md)
