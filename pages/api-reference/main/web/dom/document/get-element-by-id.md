---
title: Найти элемент по id Document::getElementById
description: Метод Document::getElementById возвращает первый элемент документа с заданным значением атрибута id или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::getElementById` находит первый элемент с заданным атрибутом `id`. Метод вызывает [getElementsByAttr](get-elements-by-attr.md) с атрибутом `id`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function getElementById($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `string` | Задает значение атрибута `id` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Web\DOM\Element](../element/index.md) или `null`, если элемента нет.

## Особенности

- Значение сравнивается строго и с учетом регистра. Число не совпадет со строкой. Для `id="5"` передайте `'5'`, а не `5`.

## Примеры

**Пример.** Код находит блок по `id` и выводит его тег:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="news"><h2 class="title">Новости</h2><a href="/news/1/" class="link">Первая</a><a href="/news/2/" class="link hot" name="top">Вторая</a></div>');

$block = $document->getElementById('news');

echo $block ? $block->getNodeName() : 'не найден';
```

Код выведет `DIV`.

## Смотрите также

- [Document::getElementsByAttr](get-elements-by-attr.md)
- [Document::getElementByClassName](get-element-by-class-name.md)
