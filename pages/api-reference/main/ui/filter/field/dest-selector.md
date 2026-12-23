---
title: Подготовить поле выбора адресатов Field::destSelector
description: Метод Field::destSelector возвращает готовое описание поля фильтра main.ui.filter с прежним селектором пользователей и отделов и подключает компонент селектора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::destSelector` возвращает описание поля для выбора пользователей, отделов и других адресатов в прежнем селекторе. Компонент `main.ui.filter` вызывает метод для полей с типом `dest_selector`.

В новом коде используйте [entitySelector](entity-selector.md). Метод `destSelector` подходит для интерфейсов, где уже настроены параметры прежнего селектора.

Сигнатура метода в классе `Bitrix\Main\UI\Filter\Field`:

```php
public static function destSelector(
    $name,
    $label = "",
    $placeholder = "",
    $multiple = false,
    $params = array(),
    $lightweight = false,
    $filterName = ''
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает код поля. По этому коду фильтр возвращает значение |
| label | `string` | Задает подпись поля в интерфейсе. По умолчанию — пустая строка |
| placeholder | `string` | Задает подсказку в пустом поле. По умолчанию — пустая строка |
| multiple | `bool` | Задает, можно ли выбрать несколько адресатов. По умолчанию — `false` |
| params | `array` | Задает настройки селектора. Ключи — в разделе [Настройки селектора](#params). По умолчанию — пустой массив |
| lightweight | `bool` | Задает, нужен ли код селектора. Если параметр равен `true`, метод не подключает компонент селектора и не добавляет ключ `HTML`. По умолчанию — `false` |
| filterName | `string` | Задает идентификатор фильтра. Метод добавляет его в конец ключа `ID`. По умолчанию — пустая строка |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

### Настройки селектора {#params}

| Ключ | Описание |
| --- | --- |
| context | Задает контекст, в котором селектор хранит последние выбранные объекты. По умолчанию — `FILTER_<код поля>` |
| contextCode | Задает тип объектов в списке последних выбранных, например `U` — только пользователи |
| enableUsers | `'N'` убирает из выбора пользователей. По умолчанию — `'Y'` |
| enableDepartments | `'N'` убирает из выбора отделы. По умолчанию — `'Y'` |
| useClientDatabase | `'N'` отключает хранение данных селектора в браузере. По умолчанию — `'Y'` |
| isNumeric | `'Y'` вместе с ключом `prefix` убирает из значения префикс. Фильтр возвращает `5` вместо `U5` |
| prefix | Задает префикс, который нужно убрать, например `U` для пользователей |
| apiVersion | Задает версию API селектора. Метод заменяет значение меньше `2` на `2` |

Метод передает остальные ключи компоненту `bitrix:main.ui.selector` в параметре `OPTIONS`. Они заменяют настройки, которые метод задает сам, например `enableLast` или `allowAddSocNetGroup`.

## Возвращаемое значение

Метод возвращает массив с описанием поля.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `ID` | `string` | Идентификатор вида `field_<код поля>`. Если задан параметр `filterName` — `field_<код поля>_<идентификатор фильтра>` |
| `TYPE` | `string` | Всегда `DEST_SELECTOR` |
| `NAME` | `string` | Код поля из параметра `name` |
| `LABEL` | `string` | Подпись из параметра `label` |
| `VALUES` | `array` | Пустые строки в ключах `_label` и `_value`. Компонент записывает туда подпись и значение из пресета |
| `MULTIPLE` | `bool` | Значение параметра `multiple` |
| `PLACEHOLDER` | `string` | Подсказка из параметра `placeholder` |
| `HTML` | `string` | Код, который подключает селектор на странице. Ключа нет, если параметр `lightweight` равен `true` |

## Особенности

- Метод подключает JavaScript-расширение `socnetlogdest`, даже если параметр `lightweight` равен `true`. Модуль `socialnetwork` регистрирует это расширение, поэтому до вызова подключите модуль методом `Loader::includeModule`.
- Если параметр `lightweight` равен `false`, метод выполняет компонент `bitrix:main.ui.selector`. Если нужен только список полей, передайте `true`. Например, так контроллер [Base](../../../controller/filter/base/index.md) готовит список полей. Когда пользователь добавляет поле в фильтр, контроллер возвращает полное описание с ключом `HTML`.
- Идентификатор селектора на странице равен коду поля и не содержит идентификатор фильтра. Если на странице два фильтра с полями этого типа, задайте полям разные коды.

## Примеры

**Пример.** Код готовит поле «Автор» в облегченном и полном виде и проверяет, есть ли в описании код селектора. На сайте должен быть установлен модуль `socialnetwork`:

```php
<?php
use Bitrix\Main\Loader;
use Bitrix\Main\UI\Filter\Field;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

if (Loader::includeModule('socialnetwork'))
{
    $params = [
        'context' => 'UNITS_FILTER_AUTHOR',
        'enableDepartments' => 'N',
        'isNumeric' => 'Y',
        'prefix' => 'U',
    ];

    $short = Field::destSelector('AUTHOR_ID', 'Автор', '', false, $params, true);
    $full = Field::destSelector('AUTHOR_ID', 'Автор', '', false, $params, false, 'units_filter');

    echo $short['ID'] . ': ' . var_export(isset($short['HTML']), true) . PHP_EOL;
    echo $full['ID'] . ': ' . var_export(isset($full['HTML']), true) . PHP_EOL;
}
```

Код выведет:

```text
field_AUTHOR_ID: false
field_AUTHOR_ID_units_filter: true
```

## Смотрите также

- [Field::entitySelector](entity-selector.md)
- [Base::getFieldAction](../../../controller/filter/base/get-field-action.md)
