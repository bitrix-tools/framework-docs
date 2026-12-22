---
title: Создать элемент Document::createElement
description: Метод Document::createElement создает элемент с заданным тегом, владельцем которого будет документ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::createElement` создает элемент с заданным тегом. Элемент не вставлен в документ. Добавьте его методом `appendChild` или `insertBefore` у документа или другого элемента.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function createElement($tagName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| tagName\* | `string` | Задает имя тега, например `div`. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Web\DOM\Element](../element/index.md). Имя тега метод приводит к верхнему регистру, например `DIV`.

## Особенности

- Метод ищет класс с именем тега в верхнем регистре в пространстве имен `Bitrix\Main\Web\DOM\Element`, например `Element\INPUT`. Файл класса `Element\Input` загрузчик по такому имени не находит, поэтому для тега `input` метод тоже создает обычный `Element`.
- Атрибуты задает метод элемента `setAttribute`, текст — дочерний узел из [createTextNode](create-text-node.md).
- Пустой элемент [saveHTML](save-html.md) выводит как одиночный тег, например `<div />`.

## Примеры

**Пример.** Код создает ссылку и добавляет ее в документ:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();

$link = $document->createElement('a');
$link->setAttribute('href', '/catalog/');
$link->appendChild($document->createTextNode('Каталог'));
$document->appendChild($link);

echo $document->saveHTML();
```

Код выведет `<a href="/catalog/">Каталог</a>`.

## Смотрите также

- [Document::createTextNode](create-text-node.md)
- [Document::createAttribute](create-attribute.md)
