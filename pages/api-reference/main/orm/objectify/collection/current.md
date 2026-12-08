---
title: Получить текущий объект обхода Collection::current
description: Метод Collection::current возвращает текущий объект обхода коллекции или false, если обход закончен.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::current` возвращает текущий объект обхода коллекции. Метод входит в интерфейс `Iterator`. В `foreach` PHP вызывает метод сам и передает результат в переменную значения.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function current()
```

## Возвращаемое значение

Метод возвращает объект [EntityObject](../entity-object/index.md). Если обход закончен или коллекция пуста, метод возвращает `false`.

## Особенности

Если обход еще не начат, метод сам копирует состав коллекции и возвращает первый объект. Остальные методы обхода [key](key.md), [next](next.md) и [valid](valid.md) так не делают. До [rewind](rewind.md) они выбрасывают `TypeError`.

## Примеры

**Пример.** Код берет первый объект коллекции без `foreach`:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

echo $languages->current()->getLid();
```

Код выведет `en`.

## Смотрите также

- [Collection::rewind](rewind.md)
- [Collection::getAll](get-all.md)
