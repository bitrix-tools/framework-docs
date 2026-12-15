---
title: Вывести контрол в административной форме BaseType::renderEditForm
description: Метод BaseType::renderEditForm возвращает HTML контрола для формы записи в административном разделе. Подключает компонент типа в режиме main.edit_form.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::renderEditForm` выводит контрол для формы записи в административном разделе, например для формы раздела инфоблока. Для этого метод подключает компонент типа в режиме `main.edit_form`.

Метод менеджера полей `$USER_FIELD_MANAGER->GetEditFormHTML` вызывает [getEditFormHtml](get-edit-form-html.md), а тот — `renderEditForm`. Менеджер вставляет результат в строку таблицы и добавляет подпись поля.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function renderEditForm(array $userField, ?array $additionalParameters): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters\* | `array`, `null` | Задает дополнительные параметры компонента |

Менеджер передает в `additionalParameters` четыре ключа:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `NAME` | `string` | Имя контрола — код поля |
| `VALUE` | `string`, `array` | Значение из описания поля или из отправленной формы. Менеджер экранирует строку |
| `VALIGN` | `string` | Ссылка на переменную. Шаблон записывает в нее выравнивание подписи — `middle` или `top` |
| `ROWCLASS` | `string` | Ссылка на переменную. Шаблон записывает в нее CSS-класс строки таблицы |

## Возвращаемое значение

Метод возвращает строку с HTML контрола для ячейки таблицы.

## Особенности

- Шаблон строкового поля берет значение из `$userField['VALUE']` и не читает ключ `VALUE` дополнительных параметров. Шаблон целочисленного поля, наоборот, выводит `VALUE` из дополнительных параметров. Передавайте одно значение в обоих ключах.
- Для множественного поля менеджер вызывает метод один раз. Шаблон сам выводит все значения и кнопку «Добавить».
- Если `ENTITY_VALUE_ID` меньше единицы или не задан, шаблон строкового поля выводит значение по умолчанию. Если значения по умолчанию нет, шаблон выводит `VALUE` из описания.

## Примеры

**Пример.** Код выводит контрол и читает выравнивание, которое выбрал шаблон. У одиночного поля подпись стоит по центру строки:

```php
<?php
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$valign = '';

$html = StringType::renderEditForm(
    [
        'USER_TYPE_ID' => 'string',
        'FIELD_NAME' => 'UF_DEMO_API_CODE',
        'MULTIPLE' => 'N',
        'EDIT_IN_LIST' => 'Y',
        'VALUE' => 'кг',
    ],
    [
        'NAME' => 'UF_DEMO_API_CODE',
        'VALUE' => 'кг',
        'VALIGN' => &$valign,
    ]
);

echo $valign . PHP_EOL;
echo trim(preg_replace('/\s+/', ' ', strip_tags($html, '<input>')));
```

Код выведет:

```text
middle
<input type="text" valign="middle" size="20" name="UF_DEMO_API_CODE" value="кг" >
```

## Смотрите также

- [getEditFormHtml](get-edit-form-html.md)
- [renderEdit](render-edit.md)
- [Вывести поле в административной форме](../../../../../cms-basics/userfields-main-rendering.md)
