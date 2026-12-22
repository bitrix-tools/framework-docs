---
title: Перенести узел в документ Document::adoptNode
description: Метод Document::adoptNode удаляет узел из родителя и назначает документ владельцем узла и его прямых потомков.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::adoptNode` готовит узел из другого документа к вставке в этот документ. Метод удаляет узел из родителя и меняет документ-владелец. Вставить узел нужно отдельно, например методом `appendChild`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function adoptNode(Node $source)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| source\* | [Bitrix\Main\Web\DOM\Node](../node/index.md) | Задает узел из другого документа |

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Error` | У узла есть атрибуты. Метод вызывает `get()` у массива атрибутов. К этому моменту узел уже удален из родителя и сменил владельца |

## Особенности

- Метод меняет владельца только у самого узла и его прямых потомков. У потомков следующих уровней владельцем остается старый документ. Вставка в них узлов нового документа завершится исключением `DomException`.
- Из-за ошибки с атрибутами метод подходит только для узлов без атрибутов. Чтобы перенести элемент с атрибутами, получите его разметку методом [saveHTML](save-html.md) и разберите ее в новом документе.
- Без переноса узел другого документа вставить нельзя. Метод `appendChild` выбросит `DomException` с кодом `WRONG_DOCUMENT_ERR`.

## Примеры

**Пример.** Код переносит элемент без атрибутов из одного документа в другой:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$source = new Document();
$source->loadHTML('<p>Первый</p><p>Второй</p>');

$target = new Document();
$paragraph = $source->getElementsByTagName('p')[1];
$target->adoptNode($paragraph);
$target->appendChild($paragraph);

echo $target->saveHTML() . PHP_EOL;
echo $source->saveHTML();
```

Код выведет `<p>Второй</p>` и `<p>Первый</p>`.

## Смотрите также

- [Document::saveHTML](save-html.md)
- [Document::loadHTML](load-html.md)
