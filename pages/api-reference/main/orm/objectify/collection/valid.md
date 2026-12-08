---
title: Проверить, не закончился ли обход Collection::valid
description: Метод Collection::valid проверяет, есть ли у обхода коллекции текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::valid` проверяет, есть ли у обхода коллекции текущий объект. Метод входит в интерфейс `Iterator`. В `foreach` PHP вызывает метод сам перед каждой итерацией.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function valid(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если текущий объект есть, и `false`, если обход закончен.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `TypeError` | Обход не начат — код еще не вызвал [rewind](rewind.md) и [current](current.md) |

## Примеры

**Пример.** Код проходит коллекцию до конца и проверяет обход:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

$languages->rewind();
$languages->next();
$languages->next();

var_dump($languages->valid());
```

Код выведет `bool(false)`.

## Смотрите также

- [Collection::rewind](rewind.md)
- [Collection::next](next.md)
