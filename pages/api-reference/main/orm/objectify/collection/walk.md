---
title: Обработать каждый объект Collection::walk
description: Метод Collection::walk вызывает функцию для каждого объекта коллекции и возвращает текущую коллекцию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::walk` вызывает функцию для каждого объекта коллекции и возвращает текущую коллекцию. Поэтому после `walk` в той же цепочке можно вызвать [save](save.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function walk(callable $callback): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию. Функция получает объект и ключ элемента. Метод не использует результат функции |

## Возвращаемое значение

Метод возвращает текущую коллекцию.

## Примеры

**Пример.** Код выводит ключ и код каждого языка:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

$languages->walk(function ($language, $key)
{
    echo $key . '=' . $language->getLid() . ' ';
});
```

Код выведет `"en"=en "ru"=ru `.

## Смотрите также

- [Collection::find](find.md)
- [Collection::filter](filter.md)
- [Коллекции](../../../../../orm/collections.md)
