---
title: Получить модификаторы выборки Field::getFetchDataModifiers
description: Метод Field::getFetchDataModifiers возвращает список модификаторов значения при выборке. При первом вызове метод собирает список из callback параметров и добавленных модификаторов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::getFetchDataModifiers` возвращает список функций, которые преобразуют значение поля после выборки из базы данных. При первом вызове метод собирает список, дальше возвращает готовый.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function getFetchDataModifiers()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает массив callable.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Callback из параметра `fetch_data_modification` вернул не массив. Текст исключения — `Fetch Data Modification for … field of … entity should return array of modifiers (callbacks)` |
| `Bitrix\Main\SystemException` | В список попал элемент, который не вызывается как callable. Текст и условие описаны на странице [Field::addFetchDataModifier](add-fetch-data-modifier.md) |

## Особенности

- Список собирается один раз. Первый вызов сначала вызывает callback из параметра `fetch_data_modification` и добавляет результат, затем добавляет отложенные элементы из [addFetchDataModifier](add-fetch-data-modifier.md).
- Обработчик выборки `Query::fetchDataModificationCallback` вызывает модификатор с четырьмя аргументами: значением, объектом запроса `Query`, строкой выборки и псевдонимом колонки. Модификатор возвращает новое значение.
- Модификаторы применяются в порядке добавления.

## Примеры

**Пример.** Код добавляет модификатор выборки и выводит их число:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('DEMO_CODE'))
    ->addFetchDataModifier(function ($value) {
        return strtoupper($value);
    });

echo count($field->getFetchDataModifiers());
```

Код выведет:

```text
1
```

## Смотрите также

- [Field::addFetchDataModifier](add-fetch-data-modifier.md)
- [Field::getSaveDataModifiers](get-save-data-modifiers.md)
