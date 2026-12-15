---
title: Вывести контрол в административном списке BaseType::renderAdminListEdit
description: Метод BaseType::renderAdminListEdit возвращает HTML контрола для правки значения прямо в строке административного списка. Подключает компонент в режиме main.admin_list_edit_html.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::renderAdminListEdit` выводит контрол в ячейке административного списка, когда пользователь включил правку выбранных строк. Для этого метод подключает компонент типа в режиме `main.admin_list_edit_html`.

Метод менеджера полей `AddUserField` вызывает [getAdminListEditHTML](get-admin-list-edit-html.md), а тот — `renderAdminListEdit`. Менеджер делает это, только если строка открыта на правку и в описании поля `EDIT_IN_LIST` равен `Y`.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function renderAdminListEdit(array $userField, ?array $additionalParameters)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters\* | `array`, `null` | Задает дополнительные параметры компонента |

Менеджер передает в `additionalParameters` два ключа, и стандартные шаблоны читают их:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `NAME` | `string` | Имя контрола вида `FIELDS[<ID записи>][<код поля>]`. Для множественного поля в конце стоит номер значения |
| `VALUE` | `mixed` | Значение контрола |

## Возвращаемое значение

Метод возвращает строку с HTML контрола. Сигнатура PHP не объявляет тип результата. Наследник может указать `string`, как делает класс `EnumType`.

## Особенности

- Имя контрола содержит идентификатор записи, потому что в форме списка может быть несколько строк с одним полем. Не заменяйте его кодом поля.
- Передавайте в `VALUE` строку без экранирования. Компонент сам экранирует символы `<`, `>` и `"`.
- Для множественного поля менеджер вызывает метод для каждого значения и еще раз — для пустого контрола нового значения. Если тип объявляет метод `getAdminListEditHtmlMulty`, менеджер передает ему все значения сразу.

## Примеры

**Пример.** Код выводит контрол для записи с идентификатором `7`:

```php
<?php
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = StringType::renderAdminListEdit(
    [
        'USER_TYPE_ID' => 'string',
        'FIELD_NAME' => 'UF_DEMO_API_CODE',
        'MULTIPLE' => 'N',
        'SETTINGS' => ['SIZE' => 5, 'MAX_LENGTH' => 10],
    ],
    [
        'NAME' => 'FIELDS[7][UF_DEMO_API_CODE]',
        'VALUE' => 'кг',
    ]
);

echo trim(preg_replace('/\s+/', ' ', $html));
```

Код выведет:

```html
<input size="5" name="FIELDS[7][UF_DEMO_API_CODE]" maxlength="10" value="кг" >
```

## Смотрите также

- [getAdminListEditHTML](get-admin-list-edit-html.md)
- [renderAdminListView](render-admin-list-view.md)
- [Вывести поле в административном списке](../../../../../cms-basics/userfields-main-rendering.md)
