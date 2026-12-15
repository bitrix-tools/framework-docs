---
title: Вывести контрол в фильтре списка BaseType::renderFilter
description: Метод BaseType::renderFilter возвращает HTML контрола для фильтра административного списка. Подключает компонент типа в режиме main.filter_html.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::renderFilter` выводит контрол, в котором пользователь задает условие по полю в фильтре административного списка. Для этого метод подключает компонент типа в режиме `main.filter_html`.

Метод менеджера полей `GetFilterHTML` вызывает [getFilterHtml](get-filter-html.md), а тот — `renderFilter`. Чтобы вывести контролы всех полей объекта, вызывайте метод менеджера `AdminListShowFilter`.

Для фильтра `main.ui.filter` этот метод не нужен. Необязательный метод типа `getFilterData` возвращает описание поля для такого фильтра.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function renderFilter(array $userField, ?array $additionalParameters): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters\* | `array`, `null` | Задает дополнительные параметры компонента |

Менеджер передает в `additionalParameters` два ключа:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `NAME` | `string` | Имя контрола. Метод `AdminListShowFilter` передает имя вида `find_<код поля>` |
| `VALUE` | `mixed` | Значение, которое пользователь ввел в фильтр |

## Возвращаемое значение

Метод возвращает строку с HTML контрола.

## Особенности

- Передавайте в `VALUE` строку без экранирования. Компонент сам экранирует символы `<`, `>` и `"`.
- Метод `AdminListShowFilter` пропускает поля с `SHOW_FILTER` = `N` и поля с базовым типом `file`.

## Примеры

**Пример.** Код выводит контрол фильтра с введенным значением:

```php
<?php
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = StringType::renderFilter(
    [
        'USER_TYPE_ID' => 'string',
        'FIELD_NAME' => 'UF_DEMO_API_CODE',
        'MULTIPLE' => 'N',
    ],
    [
        'NAME' => 'find_UF_DEMO_API_CODE',
        'VALUE' => 'кг',
    ]
);

echo trim(preg_replace('/\s+/', ' ', $html));
```

Код выведет:

```html
<input type="text" name="find_UF_DEMO_API_CODE" size="20" value="кг" >
```

## Смотрите также

- [getFilterHtml](get-filter-html.md)
- [Необязательные методы типа](index.md#optional-methods)
- [Вывести поле в административном списке](../../../../../cms-basics/userfields-main-rendering.md)
