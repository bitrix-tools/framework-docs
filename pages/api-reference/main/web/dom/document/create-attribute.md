---
title: Создать атрибут Document::createAttribute
description: Метод Document::createAttribute создает узел атрибута с именем и значением, владельцем которого будет документ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::createAttribute` создает узел атрибута. Добавить атрибут к элементу можно методом элемента `setAttributeNode`. Метод элемента `setAttribute` сам вызывает `createAttribute`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function createAttribute($name, $value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя атрибута |
| value\* | `string` | Задает значение атрибута |

Типы в таблице описывают назначение аргументов. Сигнатура PHP их не объявляет.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Web\DOM\Attr`.

## Особенности

- Имя атрибута конструктор `Attr` приводит к нижнему регистру, значение сохраняется как есть.

## Примеры

**Пример.** Код создает атрибут и добавляет его к элементу:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();

$image = $document->createElement('img');
$image->setAttributeNode($document->createAttribute('alt', 'Логотип'));
$document->appendChild($image);

echo $document->saveHTML();
```

Код выведет `<img alt="Логотип" />`.

## Смотрите также

- [Document::createElement](create-element.md)
