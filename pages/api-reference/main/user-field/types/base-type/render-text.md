---
title: Получить значение без разметки BaseType::renderText
description: Метод BaseType::renderText возвращает значение пользовательского поля текстом, без HTML-тегов. Подключает компонент типа в режиме main.public_text.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::renderText` возвращает значение поля текстом, без тегов оформления. Для этого метод подключает компонент типа в режиме `main.public_text`.

Метод менеджера полей `$USER_FIELD_MANAGER->getPublicText` вызывает [getPublicText](get-public-text.md), а тот — `renderText`. Модули ядра берут этот текст, например, для поисковых индексов CRM и пользователей.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function renderText(array $userField): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |

В отличие от других методов `render*`, `renderText` не принимает дополнительные параметры. Передавайте значение в ключе `VALUE` описания поля.

## Возвращаемое значение

Метод возвращает строку. Шаблон строкового поля соединяет значения множественного поля через запятую с пробелом.

## Особенности

Экранирование текста зависит от типа поля:

- шаблон строкового поля экранирует спецсимволы,
- шаблоны типов `date` и `datetime` ничего не экранируют,
- шаблон типа `boolean` ничего не экранирует и выводит подписи из настройки `LABEL` в исходном виде.

Если выводите текст в HTML, экранируйте результат типов `date`, `datetime` и `boolean` сами. Результат строкового поля не экранируйте повторно.

Если нужен обычный текст, например для письма или файла, верните исходные символы функцией `htmlspecialcharsback`. Вызывайте ее только для типов, шаблон которых экранирует значение.

## Примеры

**Пример.** Код получает текст множественного поля, а затем возвращает исходные символы:

```php
<?php
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$text = StringType::renderText([
    'USER_TYPE_ID' => 'string',
    'FIELD_NAME' => 'UF_DEMO_API_CODE',
    'MULTIPLE' => 'Y',
    'VALUE' => ['кг', 'м > см'],
]);

echo $text . PHP_EOL;
echo htmlspecialcharsback($text);
```

Код выведет:

```text
кг, м &gt; см
кг, м > см
```

## Смотрите также

- [getPublicText](get-public-text.md)
- [renderView](render-view.md)
- [Вывести поле в публичной части](../../../../../cms-basics/userfields-main-rendering.md)
