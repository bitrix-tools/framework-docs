---
title: Получить обязательное значение поля EntityObject::require
description: Метод EntityObject::require возвращает значение поля объекта ORM, а если значения в объекте нет, выбрасывает исключение SystemException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::require` возвращает значение поля, как [get](get.md). Если значения в объекте нет, метод выбрасывает исключение, а не возвращает `null`. Это универсальная форма именованных методов вида `requireName`.

Метод нужен, когда дальнейший код не может работать без значения поля, например когда поле не попало в `select` выборки.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function require($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля ORM-класса. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает несохраненное значение поля, если оно есть, иначе значение, прочитанное из базы данных.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе |
| `Bitrix\Main\SystemException` | У поля нет ни несохраненного, ни прочитанного значения. Текст исключения — `<ПОЛЕ> value is required for further operations` |

## Особенности

- Метод считает значением и `null`, прочитанное из базы данных, и вернет `null` без исключения.
- Если свой класс объекта объявляет именованный метод, например `requireName`, метод `require('NAME')` вызывает его.

## Примеры

**Пример.** Код выбирает язык только с полем `LID` и запрашивает два поля. Значения поля `NAME` в объекте нет:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\SystemException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$language = LanguageTable::getList([
    'select' => ['LID'],
    'filter' => ['=LID' => 'en'],
])->fetchObject();

echo $language->require('LID') . "\n";

try
{
    $language->require('NAME');
}
catch (SystemException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
en
NAME value is required for further operations
```

## Смотрите также

- [EntityObject::get](get.md)
- [EntityObject::fill](fill.md)
- [EntityObject::isFilled](is-filled.md)
