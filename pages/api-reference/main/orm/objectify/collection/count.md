---
title: Получить число объектов Collection::count
description: Метод Collection::count возвращает число объектов в коллекции. Его вызывает функция count().
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::count` возвращает число объектов в коллекции. Метод реализует интерфейс `Countable`, поэтому функция `count($collection)` возвращает то же число. Запроса к базе данных нет.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function count(): int
```

## Возвращаемое значение

Метод возвращает число объектов в коллекции. Метод не учитывает объекты, которые убрал метод [remove](remove.md).

## Примеры

**Пример.** Код считает объекты коллекции языков:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

echo $languages->count() . ' ' . count($languages);
```

Код выведет `2 2`.

## Смотрите также

- [Collection::isEmpty](is-empty.md)
