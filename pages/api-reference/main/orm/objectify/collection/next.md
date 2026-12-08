---
title: Перейти к следующему объекту Collection::next
description: Метод Collection::next переводит обход коллекции на следующий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::next` переводит обход коллекции на следующий объект. Метод входит в интерфейс `Iterator`. В `foreach` PHP вызывает метод сам после каждой итерации.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function next(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `TypeError` | Обход не начат — код еще не вызвал [rewind](rewind.md) и [current](current.md) |

## Примеры

**Пример.** Код обходит коллекцию без `foreach`:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

for ($languages->rewind(); $languages->valid(); $languages->next())
{
    echo $languages->current()->getLid() . ' ';
}
```

Код выведет `en ru `.

## Смотрите также

- [Collection::rewind](rewind.md)
- [Collection::valid](valid.md)
