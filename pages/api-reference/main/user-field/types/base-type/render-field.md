---
title: Вывести поле в заданном режиме BaseType::renderField
description: Метод BaseType::renderField выводит пользовательское поле компонентом типа. Вызывающий код задает режим вывода в ключе mode и может указать запасные режимы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::renderField` выводит поле в режиме, который задает вызывающий код. Для этого метод подключает компонент типа и возвращает его HTML.

Остальные методы `render*` подставляют режим сами, а `renderField` берет его из ключа `mode`. Используйте метод, если выводите поле шаблоном со своим именем.

Ядро вызывает метод через `$USER_FIELD_MANAGER->renderField` и через класс [Bitrix\Main\UserField\Renderer](../../renderer/index.md).

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function renderField(array $userField, ?array $additionalParameters = []): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters | `array`, `null` | Задает дополнительные параметры компонента. По умолчанию — пустой массив |

Базовый класс компонентов читает такие ключи `additionalParameters`:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `mode` | `string`, `array` | Режим вывода — имя папки шаблона. Из массива компонент берет первый режим, для которого есть папка. Без ключа — `.default` |
| `mediaType` | `string` | Имя файла шаблона без расширения — `.default` или `mobile`. Для другого значения компонент выводит сообщение об ошибке. По умолчанию — `.default` |
| `NAME` | `string` | Имя контрола. По умолчанию — код поля |
| `VALUE` | `mixed` | Значение, которое компонент выводит вместо `VALUE` из описания поля. Компоненты типов `date` и `datetime` читают его, только если `bVarsFromForm` равен `true` |
| `bVarsFromForm` | `bool` | Со значением `true` компонент берет значение из параметров запроса |
| `FORCE_USE_VALUE` | `string` | Со значением `Y` компонент выводит `VALUE` из описания поля и для новой записи |

Остальные ключи зависят от шаблона.

## Возвращаемое значение

Метод возвращает строку с HTML, который вывел компонент.

## Особенности

{% note warning "" %}

Всегда передавайте режим, например `BaseType::MODE_VIEW`. Без ключа `mode` стандартный компонент строкового поля выводит значение без экранирования, и скрипт из значения поля выполнится в браузере.

{% endnote %}

Если нет папки ни для одного из переданных режимов, компонент тоже берет шаблон `.default`, а PHP выдает предупреждение. Когда добавляете свой режим, указывайте и запасной, например `['main.card', BaseType::MODE_VIEW]`.

## Примеры

**Пример.** Код запрашивает режим `main.card`, которого нет у компонента, и запасной режим просмотра. Затем код выводит то же значение без режима:

```php
<?php
use Bitrix\Main\UserField\Types\BaseType;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$userField = [
    'USER_TYPE_ID' => 'string',
    'FIELD_NAME' => 'UF_DEMO_API_CODE',
    'MULTIPLE' => 'N',
    'VALUE' => '<kg>',
];

$html = StringType::renderField($userField, [
    'mode' => ['main.card', BaseType::MODE_VIEW],
]);

echo trim(strip_tags($html)) . PHP_EOL;
echo trim(StringType::renderField($userField));
```

Код выведет:

```text
&lt;kg&gt;
<kg>
```

## Смотрите также

- [Режимы вывода](index.md#modes)
- [renderView](render-view.md)
- [Отрисовка пользовательских полей в главном модуле](../../../../../cms-basics/userfields-main-rendering.md)
