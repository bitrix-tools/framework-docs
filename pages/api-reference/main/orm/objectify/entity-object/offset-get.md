---
title: Прочитать поле как элемент массива EntityObject::offsetGet
description: Метод EntityObject::offsetGet реализует ArrayAccess. Обращение $object['FIELD'] возвращает значение поля объекта ORM, как метод get.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::offsetGet` реализует метод интерфейса `ArrayAccess`. PHP вызывает его для чтения `$object['NAME']`. Метод возвращает значение поля через [get](get.md), поэтому код, написанный для массивов из `fetch`, работает и с объектом.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
#[\ReturnTypeWillChange]
public function offsetGet($offset)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `string` | Задает имя поля ORM-класса. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает значение поля, как [get](get.md). Если у поля нет значения или оно равно `null`, метод возвращает `null`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе. Исключение возникает и для runtime-поля, которое запрос добавил в объект |

## Особенности

- Сначала метод вызывает [offsetExists](offset-exists.md). Поэтому обращение `$object['FIELD']` не читает runtime-поля, хотя в коде метода есть ветка для них. Для runtime-полей используйте [get](get.md).
- Если свой класс объекта объявляет именованный метод, например `getName`, обращение `$object['NAME']` вызывает его через `get`. Это происходит, только если у поля есть значение, отличное от `null`. Иначе обращение сразу возвращает `null`.

## Примеры

**Пример.** Код читает язык `en` объектом и обращается к полям как к элементам массива:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$language = LanguageTable::getByPrimary('en')->fetchObject();

echo $language['LID'] . ' ' . $language['name'];
```

Код выведет `en English`.

## Смотрите также

- [EntityObject::get](get.md)
- [EntityObject::offsetExists](offset-exists.md)
- [EntityObject::offsetSet](offset-set.md)
- [Объекты](../../../../../orm/objects.md)
