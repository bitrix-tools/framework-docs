---
title: Поднять предел pcre.backtrack_limit Ini::adjustPcreBacktrackLimit
description: Метод Ini::adjustPcreBacktrackLimit поднимает директиву pcre.backtrack_limit до заданного значения, если текущий предел меньше. Предел метод не снижает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Ini::adjustPcreBacktrackLimit` поднимает директиву `pcre.backtrack_limit` до заданного значения. Вызовите метод перед тем, как разобрать длинную строку регулярным выражением.

Сигнатура метода в классе `Bitrix\Main\Config\Ini`:

```php
public static function adjustPcreBacktrackLimit(int $val): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| val\* | `int` | Задает нужный предел, например длину строки в байтах |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод меняет директиву, только если `val` больше нуля и текущий предел меньше `val`. Предел больше `val` метод оставляет как есть.
- Если директиву изменить не удалось, метод не выдает ошибку. Проверить результат можно методом [getInt](get-int.md).

## Примеры

**Пример.** Код поднимает предел до длины строки в 2 000 000 байт и пробует уменьшить его до 1 000:

```php
<?php
use Bitrix\Main\Config\Ini;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$content = str_repeat('a', 2000000);

Ini::adjustPcreBacktrackLimit(strlen($content));
echo Ini::getInt('pcre.backtrack_limit') . "\n";

Ini::adjustPcreBacktrackLimit(1000);
echo Ini::getInt('pcre.backtrack_limit') . "\n";
```

Для предела по умолчанию 1 000 000 код выведет:

```text
2000000
2000000
```

## Смотрите также

- [Ini::getInt](get-int.md)
