---
title: Задать этап страницы SqlTrackerQuery::setState
description: Метод SqlTrackerQuery::setState задает код этапа страницы, на котором выполнен запрос, и возвращает тот же объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::setState` задает код этапа страницы, на котором выполнен запрос. Классический API вызывает его, когда записывает в трассировщик запрос `$DB->Query`, и передает значение глобальной переменной `$GLOBALS['BX_STATE']`.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function setState($state)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| state\* | `string` | Задает код этапа страницы. Метод приводит значение к строке |

Сигнатура PHP не объявляет тип `state`.

Файлы пролога и эпилога модуля `main` меняют переменную `$GLOBALS['BX_STATE']`, в том числе для административного раздела:

| Код | Этап |
| --- | --- |
| `PB` | Файл `prolog_before.php` |
| `PA` | Файл `prolog_after.php` до рабочей области |
| `WA` | Рабочая область страницы — с конца файла `prolog_after.php` до эпилога |
| `EB` | Файл `epilog_before.php` |
| `EA` | Файл `epilog_after.php` |

## Возвращаемое значение

Метод возвращает тот же объект `SqlTrackerQuery`, поэтому вызовы можно объединять в цепочку.

## Примеры

**Пример.** Код задает запросу текущий этап страницы и выводит его:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query =
    (new SqlTracker())
        ->getNewTrackerQuery()
        ->setSql('SELECT 1')
        ->setState($GLOBALS['BX_STATE'])
;

echo $query->getState();
```

Код выведет `PB`.

Скрипт примера подключает только `prolog_before.php`, поэтому этап — `PB`.

## Смотрите также

- [SqlTrackerQuery::getState](get-state.md)
