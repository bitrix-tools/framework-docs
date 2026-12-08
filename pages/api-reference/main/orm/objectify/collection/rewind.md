---
title: Начать обход коллекции Collection::rewind
description: Метод Collection::rewind запоминает текущий состав коллекции и ставит обход на первый объект. Его вызывает foreach.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::rewind` начинает обход коллекции. Метод входит в интерфейс `Iterator`. PHP вызывает метод сам в начале `foreach`. Метод копирует текущий состав коллекции и ставит обход на первый объект копии.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function rewind(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Обход идет по копии состава. Поэтому объекты можно убирать из коллекции и добавлять в нее внутри `foreach`. Цикл пройдет по всем объектам, которые были в начале обхода.

Снимок состава у коллекции один. Методы [find](find.md), [filter](filter.md), [walk](walk.md), [collectValues](collect-values.md), [merge](merge.md) и вложенный `foreach` по той же коллекции начинают обход заново и сбивают внешний цикл — он может стать бесконечным. Внутри `foreach` по коллекции обходите для таких вызовов массив [getAll](get-all.md).

## Примеры

**Пример.** Код убирает языки внутри `foreach`. Цикл проходит оба объекта:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

foreach ($languages as $language)
{
    $languages->remove($language);
    echo $language->getLid() . ' ';
}

echo count($languages);
```

Код выведет `en ru 0`.

## Смотрите также

- [Collection::current](current.md)
- [Collection::valid](valid.md)
