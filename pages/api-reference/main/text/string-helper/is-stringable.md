---
title: Проверить, можно ли привести значение к строке StringHelper::isStringable
description: Статический метод StringHelper::isStringable возвращает true для скалярных значений, null и объектов с методом __toString и false для массивов и других объектов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `StringHelper::isStringable` проверяет, можно ли привести значение к строке без ошибки. Метод нужен перед выражением `(string) $value`, когда тип значения заранее неизвестен.

Сигнатура метода в классе `Bitrix\Main\Text\StringHelper`:

```php
public static function isStringable($value): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Задает значение для проверки |

## Возвращаемое значение

Метод возвращает `true` для значений, которые приводятся к строке:

- строк, чисел и значений `bool`,
- `null`,
- объектов с методом `__toString`, например `Bitrix\Main\Web\Uri`.

Метод возвращает `false` для массивов и объектов без метода `__toString`.

## Примеры

**Пример.** Код выводит строкой только те значения массива, которые можно привести к строке:

```php
<?php
use Bitrix\Main\Text\StringHelper;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$values = [
    'unit' => 'кг',
    'count' => 5,
    'link' => new Uri('/catalog/'),
    'sizes' => ['S', 'M'],
    'options' => new \stdClass(),
];

foreach ($values as $key => $value)
{
    if (StringHelper::isStringable($value))
    {
        echo $key . ': ' . (string)$value . PHP_EOL;
    }
}
```

Код выведет строки для `unit`, `count` и `link`. Элементы `sizes` и `options` код пропустит:

```text
unit: кг
count: 5
link: /catalog/
```

## Смотрите также

- [StringHelper::str_replace](str-replace.md)
