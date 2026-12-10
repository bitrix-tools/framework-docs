---
title: Создать текстовый узел Document::createTextNode
description: Метод Document::createTextNode создает текстовый узел, владельцем которого будет документ. При выводе текст экранируется.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::createTextNode` создает текстовый узел. Текст хранится как есть, а [saveHTML](save-html.md) экранирует его при выводе.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function createTextNode($text)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text\* | `string` | Задает текст. Экранировать HTML заранее не нужно |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Web\DOM\Text`.

## Особенности

- Внутри `SCRIPT` и `STYLE` текст выводится без экранирования.

## Примеры

**Пример.** Код добавляет в абзац текст со спецсимволами:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();

$paragraph = $document->createElement('p');
$paragraph->appendChild($document->createTextNode('Цена < 100 & скидка'));
$document->appendChild($paragraph);

echo $document->saveHTML();
```

Код выведет `<p>Цена &lt; 100 &amp; скидка</p>`.

## Смотрите также

- [Document::createElement](create-element.md)
- [Document::createComment](create-comment.md)
