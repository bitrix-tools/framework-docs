---
title: Получить логическое значение директивы Ini::getBool
description: Метод Ini::getBool читает директиву php.ini и возвращает true, если ее значение 1 или On в любом регистре.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Ini::getBool` читает текущее значение директивы `php.ini` и возвращает ее как логическое значение.

Сигнатура метода в классе `Bitrix\Main\Config\Ini`:

```php
public static function getBool(string $param): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| param\* | `string` | Задает имя директивы, например `display_errors` |

## Возвращаемое значение

Метод возвращает `true`, если значение директивы равно `On` в любом регистре или числу `1`. Числовые строки вроде `01` и `1.0` метод тоже считает единицей. Для остальных значений метод возвращает `false`, в том числе для `yes`, `true` и для директивы, которой нет в PHP.

## Примеры

**Пример.** Код временно включает директиву `display_errors`, читает ее и возвращает прежнее значение:

```php
<?php
use Bitrix\Main\Config\Ini;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$previous = ini_set('display_errors', 'On');

try
{
    var_dump(Ini::getBool('display_errors'));
    var_dump(Ini::getBool('unknown.directive'));
}
finally
{
    ini_set('display_errors', $previous);
}
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Ini::getInt](get-int.md)
