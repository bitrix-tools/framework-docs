---
title: Получить HTML контрола для фильтра BaseType::getFilterHtml
description: Метод BaseType::getFilterHtml вызывает renderFilter и возвращает HTML контрола для фильтра административного списка. Менеджер полей добавляет к нему подпись.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::getFilterHtml` возвращает HTML контрола для фильтра административного списка. Для этого метод вызывает [renderFilter](render-filter.md) с теми же аргументами.

Метод менеджера полей `$USER_FIELD_MANAGER->GetFilterHTML` получает контрол через `getFilterHtml`.

Чтобы изменить контрол, переопределите `renderFilter`. Переопределяйте `getFilterHtml`, если фильтровать по полю нельзя. Например, класс `FileType` возвращает из него `&nbsp;`.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function getFilterHtml(array $userField, ?array $additionalParameters): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters\* | `array`, `null` | Задает дополнительные параметры компонента — `NAME` и `VALUE` |

## Возвращаемое значение

Метод возвращает строку с HTML — результат `renderFilter`. Менеджер вставляет ее в строку таблицы и добавляет подпись из ключа `LIST_FILTER_LABEL` описания поля. Если подписи нет, менеджер выводит код поля.

## Примеры

**Пример.** Менеджер вызывает `getFilterHtml` и оборачивает контрол в строку формы фильтра:

```php
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER_FIELD_MANAGER;

$userField = [
    'USER_TYPE_ID' => 'string',
    'USER_TYPE' => $USER_FIELD_MANAGER->GetUserType('string'),
    'FIELD_NAME' => 'UF_DEMO_API_CODE',
    'MULTIPLE' => 'N',
    'LIST_FILTER_LABEL' => 'Код единицы',
];

$html = $USER_FIELD_MANAGER->GetFilterHTML($userField, 'find_UF_DEMO_API_CODE', 'кг');

echo preg_replace('/\s+/', ' ', $html);
```

Код выведет:

```html
<tr><td>Код единицы:</td><td> <input type="text" name="find_UF_DEMO_API_CODE" size="20" value="кг" > </td></tr>
```

## Смотрите также

- [renderFilter](render-filter.md)
- [Вывести поле в административном списке](../../../../../cms-basics/userfields-main-rendering.md)
