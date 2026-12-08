---
title: Найти объект по условию Collection::find
description: Метод Collection::find возвращает первый объект коллекции, для которого функция вернула true.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::find` возвращает первый объект коллекции, для которого функция вернула `true`. Метод проверяет объекты коллекции по порядку и не обращается к базе данных.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function find(callable $callback): ?EntityObject
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию проверки. Функция получает объект и ключ элемента и возвращает значение, которое метод приводит к `true` или `false` |

## Возвращаемое значение

Метод возвращает первый подходящий объект [EntityObject](../entity-object/index.md). Если подходящего объекта нет, метод возвращает `null`.

## Примеры

**Пример.** Код ищет язык по названию:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);
$languages->fill(['NAME']);

$language = $languages->find(function ($language, $key)
{
    return $language->getName() === 'Russian';
});

echo $language->getLid();
```

Код выведет `ru`.

## Смотрите также

- [Collection::filter](filter.md)
- [Collection::getByPrimary](get-by-primary.md)
