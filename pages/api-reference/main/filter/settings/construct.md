---
title: Создать настройки фильтра Settings::__construct
description: Конструктор Settings сохраняет идентификатор фильтра из ключа ID и выбрасывает Bitrix\Main\ArgumentException, если значения нет или это пустая строка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Settings::__construct` сохраняет идентификатор фильтра из ключа `ID` массива параметров. Значение возвращает метод [getID](get-id.md).

Сигнатура метода в классе `Bitrix\Main\Filter\Settings`:

```php
function __construct(array $params)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| params\* | `array` | Задает параметры настроек. Конструктор читает ключ `ID` — идентификатор фильтра |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | В массиве `params` нет ключа `ID` или его значение — пустая строка `''`. Параметр исключения — `params` |

## Особенности

Конструктор сравнивает идентификатор с пустой строкой строго. Значение `0` не равно `''`, поэтому конструктор его принимает и сохраняет, а [getID](get-id.md) возвращает `0`.

Оператор `??` считает `null` отсутствующим значением. Для `['ID' => null]` идентификатор становится пустой строкой, и конструктор выбрасывает исключение.

## Примеры

**Пример.** Код создает настройки для четырех наборов параметров и выводит результат или исключение:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Filter\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cases = [
    'grid' => ['ID' => 'grid'],
    'zero' => ['ID' => 0],
    'null' => ['ID' => null],
    'empty' => [],
];

foreach ($cases as $name => $params)
{
    try
    {
        $settings = new Settings($params);
        echo $name . ': ' . var_export($settings->getID(), true) . PHP_EOL;
    }
    catch (ArgumentException $exception)
    {
        echo $name . ': ArgumentException, parameter=' . $exception->getParameter() . PHP_EOL;
    }
}
```

Код выведет:

```text
grid: 'grid'
zero: 0
null: ArgumentException, parameter=params
empty: ArgumentException, parameter=params
```

## Смотрите также

- [Settings::getID](get-id.md)
- [Filter::__construct](../filter/construct.md)
