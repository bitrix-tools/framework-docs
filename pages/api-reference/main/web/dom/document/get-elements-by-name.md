---
title: Найти элементы по атрибуту name Document::getElementsByName
description: Метод Document::getElementsByName возвращает элементы документа с заданным значением атрибута name.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::getElementsByName` находит элементы с заданным атрибутом `name`, например поля формы. Метод вызывает [getElementsByAttr](get-elements-by-attr.md) с атрибутом `name`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function getElementsByName($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает значение атрибута `name` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает массив найденных элементов в порядке их следования в документе. Если элементов нет, метод возвращает пустой массив. Код метода предусматривает объект `NodeList` при `Node::$isNodeListAsArray`, равном `false`, но этот режим не работает. Документ в нем не создается, конструктор выбрасывает `\TypeError`.

## Особенности

- Значение сравнивается строго и с учетом регистра.

## Примеры

**Пример.** Код находит элементы с `name="top"`:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="news"><h2 class="title">Новости</h2><a href="/news/1/" class="link">Первая</a><a href="/news/2/" class="link hot" name="top">Вторая</a></div>');

echo count($document->getElementsByName('top'));
```

Код выведет `1`.

## Смотрите также

- [Document::getElementsByAttr](get-elements-by-attr.md)
