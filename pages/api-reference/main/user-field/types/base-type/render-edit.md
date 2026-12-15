---
title: Вывести контрол в публичной форме BaseType::renderEdit
description: Метод BaseType::renderEdit возвращает HTML контрола, в котором пользователь меняет значение поля в публичной форме. Подключает компонент типа в режиме main.edit.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::renderEdit` выводит контрол для публичной формы. Для этого метод подключает компонент типа в режиме `main.edit`.

Метод менеджера полей `$USER_FIELD_MANAGER->GetPublicEdit` вызывает `renderEdit` напрямую, без метода [getPublicEdit](get-public-edit.md). Ссылка на `renderEdit` лежит в ключе `EDIT_CALLBACK` [описания типа](get-user-type-description.md). Чтобы изменить контрол, переопределите `renderEdit`.

Для формы в административном разделе ядро использует другой режим и метод [renderEditForm](render-edit-form.md).

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function renderEdit(array $userField, ?array $additionalParameters = []): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters | `array`, `null` | Задает дополнительные параметры компонента. По умолчанию — пустой массив |

Общие ключи `additionalParameters` описаны на странице [renderField](render-field.md). Метод заменяет значение ключа `mode` на `main.edit`. Шаблоны строкового и числового полей читают еще два ключа:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `attribute` | `array` | Атрибуты тега в виде `имя => значение`. Ключ `class` может быть массивом классов |
| `SHOW_BUTTON` | `string` | Со значением `N` шаблон не выводит кнопку «Добавить» у множественного поля |

## Возвращаемое значение

Метод возвращает строку с HTML контрола. Для множественного поля строка содержит контрол каждого значения.

## Особенности

- Компонент добавляет к имени контрола множественного поля суффикс `[]`, если его еще нет.
- Если в описании поля `EDIT_IN_LIST` отличается от `Y`, стандартные шаблоны выводят заблокированный контрол. Исключение — типы `boolean` и `file`. Их шаблоны режима `main.edit` не читают этот ключ.
- После ошибки в форме передайте `bVarsFromForm` со значением `true` и не передавайте `VALUE`. Компонент возьмет значение из параметра запроса с кодом поля, даже если вы передали в `NAME` другое имя.

## Примеры

**Пример.** Код выводит контрол со своим именем и подсказкой внутри поля:

```php
<?php
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = StringType::renderEdit(
    [
        'USER_TYPE_ID' => 'string',
        'FIELD_NAME' => 'UF_DEMO_API_CODE',
        'MULTIPLE' => 'N',
        'EDIT_IN_LIST' => 'Y',
        'VALUE' => 'кг',
    ],
    [
        'NAME' => 'unit',
        'attribute' => ['placeholder' => 'Код единицы'],
    ]
);

echo trim(preg_replace('/\s+/', ' ', strip_tags($html, '<input>')));
```

Код выведет:

```html
<input placeholder="Код единицы" class="fields string " name="unit" tabindex="0" type="text" size="20" value="кг" >
```

## Смотрите также

- [renderView](render-view.md)
- [Вывести поле в публичной части](../../../../../cms-basics/userfields-main-rendering.md)
