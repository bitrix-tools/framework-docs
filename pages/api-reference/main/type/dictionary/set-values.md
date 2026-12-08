---
title: Заменить все значения Dictionary::setValues
description: Метод Dictionary::setValues заменяет все значения словаря переданным массивом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dictionary::setValues` заменяет все значения словаря и удаляет прежние.

Сигнатура метода в классе `Bitrix\Main\Type\Dictionary`:

```php
public function setValues($values)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| values\* | `array` | Задает новые значения словаря |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не проверяет тип аргумента. Если передать строку или число, вызов пройдет без ошибки. Следующие операции со словарем, например `get` с нечисловым ключом, `count` или `foreach`, завершатся ошибкой PHP `TypeError`.

У наследников `ParameterDictionary`, например [Request](../../request/index.md) и [HttpRequest](../../http-request/index.md), метод выбрасывает `Bitrix\Main\NotSupportedException`.

## Примеры

**Пример.** Код заменяет значения словаря новым массивом:

```php
<?php
use Bitrix\Main\Type\Dictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$units = new Dictionary(['kg' => 'Kilogram', 'm' => 'Meter']);

$units->setValues(['l' => 'Liter']);

var_dump($units->get('kg'));
echo $units->get('l');
```

Код выведет `NULL` и `Liter`.

## Смотрите также

- [Dictionary::set](set.md)
- [Dictionary::clear](clear.md)
