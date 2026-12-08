---
title: Добавить объекты другой коллекции Collection::merge
description: Метод Collection::merge добавляет в коллекцию объекты другой коллекции того же класса и возвращает текущую коллекцию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::merge` добавляет в коллекцию объекты другой коллекции того же класса. Метод не создает новую коллекцию, а меняет и возвращает текущую.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function merge(?self $collection): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| collection\* | `Collection`, `null` | Задает коллекцию того же класса. Если `null`, метод ничего не делает |

## Возвращаемое значение

Метод возвращает текущую коллекцию.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Класс переданной коллекции отличается от класса текущей |

## Особенности

- Метод добавляет каждый объект через [add](add.md) и пропускает объект с ключом, который уже есть в коллекции.
- Добавленные объекты получают отметку «добавлен». После этого [filter](filter.md) для коллекции выбрасывает исключение.

## Примеры

**Пример.** Код объединяет две коллекции языков. Метод не добавляет объект `en` из второй коллекции:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en']);
$languages->merge(LanguageTable::wakeUpCollection(['en', 'ru']));

echo implode(',', $languages->getLidList());
```

Код выведет `en,ru`.

## Смотрите также

- [Collection::add](add.md)
- [Collection::filter](filter.md)
