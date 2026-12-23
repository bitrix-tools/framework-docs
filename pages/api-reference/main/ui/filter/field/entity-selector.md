---
title: Подготовить поле выбора объектов Field::entitySelector
description: Метод Field::entitySelector возвращает готовое описание поля фильтра main.ui.filter, в котором пользователь выбирает объекты в диалоге ui.entity-selector.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::entitySelector` возвращает описание поля для выбора пользователей, отделов, проектов и других объектов в диалоге [ui.entity-selector](../../../../../ui/entity-selector/index.md). Компонент `main.ui.filter` вызывает метод для полей с типом `entity_selector`.

Сигнатура метода в классе `Bitrix\Main\UI\Filter\Field`:

```php
public static function entitySelector(
    string $name,
    string $label = '',
    string $placeholder = '',
    array $params = [],
    string $filterName = ''
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает код поля. По этому коду фильтр возвращает значение |
| label | `string` | Задает подпись поля в интерфейсе. По умолчанию — пустая строка |
| placeholder | `string` | Задает подсказку в пустом поле. По умолчанию — пустая строка |
| params | `array` | Задает настройки выбора. Ключи описаны ниже. По умолчанию — пустой массив |
| filterName | `string` | Задает идентификатор фильтра. Метод добавляет его в конец ключа `ID`. По умолчанию — пустая строка |

Ключи массива `params`:

| Ключ | Тип | Описание |
| --- | --- | --- |
| multiple | `bool` | Задает, можно ли выбрать несколько объектов. По умолчанию — `false` |
| dialogOptions | `array` | Задает параметры диалога, например `entities` и `context`. Подробнее — в статье [Диалог](../../../../../ui/entity-selector/dialog.md). По умолчанию — пустой массив |
| addEntityIdToResult | `string` | Значение `'Y'` добавляет в результат тип объекта. Фильтр возвращает JSON-строку вида `["user","1"]` вместо идентификатора. По умолчанию — `false` |
| showDialogOnEmptyInput | `bool` | Задает, открывать ли диалог, пока пользователь не ввел текст. По умолчанию — `true` |

## Возвращаемое значение

Метод возвращает массив с описанием поля.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `ID` | `string` | Идентификатор вида `field_<код поля>`. Если задан параметр `filterName` — `field_<код поля>_<идентификатор фильтра>` |
| `TYPE` | `string` | Всегда `ENTITY_SELECTOR` |
| `NAME` | `string` | Код поля из параметра `name` |
| `LABEL` | `string` | Подпись из параметра `label` |
| `VALUES` | `array` | Пустые строки в ключах `_label` и `_value`. Компонент записывает туда подпись и значение из пресета |
| `MULTIPLE` | `bool` | Значение ключа `multiple` |
| `PLACEHOLDER` | `string` | Подсказка из параметра `placeholder` |
| `DIALOG_OPTIONS` | `array` | Значение ключа `dialogOptions` |
| `ADD_ENTITY_ID_TO_RESULT` | `string` или `bool` | Значение ключа `addEntityIdToResult` |
| `SHOW_DIALOG_ON_EMPTY_INPUT` | `bool` | Значение ключа `showDialogOnEmptyInput` |

## Особенности

- Метод записывает значения из `params` без преобразования. При прямом вызове передавайте в `multiple` логическое значение. JavaScript-код считает строку `'N'` истинной. Для полей из параметра `FILTER` метод `FieldAdapter::adapt` преобразует значение `'Y'`.
- Чтобы получать только идентификатор объекта, не передавайте ключ `addEntityIdToResult`. JavaScript-код добавляет тип объекта только при значении `'Y'`, а серверный код компонента считает включенным любое непустое значение, в том числе `'N'`.
- Метод не проверяет, есть ли типы объектов из `dialogOptions`, и не подключает модули.

## Примеры

**Пример.** Код готовит поле «Ответственный» для выбора нескольких пользователей в фильтре `units_filter`:

```php
<?php
use Bitrix\Main\UI\Filter\Field;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = Field::entitySelector(
    'RESPONSIBLE_ID',
    'Ответственный',
    'Выберите сотрудников',
    [
        'multiple' => true,
        'dialogOptions' => [
            'context' => 'units_filter',
            'entities' => [
                ['id' => 'user'],
            ],
        ],
    ],
    'units_filter'
);

echo $field['ID'] . PHP_EOL;
echo json_encode($field['DIALOG_OPTIONS']) . PHP_EOL;
var_dump($field['MULTIPLE'], $field['SHOW_DIALOG_ON_EMPTY_INPUT']);
```

Код выведет:

```text
field_RESPONSIBLE_ID_units_filter
{"context":"units_filter","entities":[{"id":"user"}]}
bool(true)
bool(true)
```

## Смотрите также

- [Обзор ui.entity-selector](../../../../../ui/entity-selector/index.md)
- [Field::destSelector](dest-selector.md)
- [Field::customEntity](custom-entity.md)
