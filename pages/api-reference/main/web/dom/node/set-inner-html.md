---
title: Заменить детей разметкой Node::setInnerHTML
description: Метод Node::setInnerHTML удаляет детей узла и разбирает новую разметку парсером документа-владельца.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::setInnerHTML` заменяет детей узла разметкой из строки.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function setInnerHTML($html)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| html\* | `string` | Разметка детей |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Прежние дети удаляются по одному методом [removeChild](remove-child.md), поэтому у них сбрасывается родитель.
- Новую разметку разбирает парсер документа узла, поэтому узел без документа метод не принимает: обращение к парсеру у `null` прерывается ошибкой PHP.
- Парсер добавляет текстовые узлы между тегами: после разбора `<span>Новый</span>` первым ребенком становится текстовый узел.
- Пустая строка очищает список детей.

## Примеры

**Пример.** Код заменяет детей блока и смотрит разметку до и после:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->appendChild($document->createElement('h2'));

echo 'До: ', $div->getInnerHTML(), PHP_EOL;

$div->setInnerHTML('<span>Новый</span>');

echo 'После: ', $div->getInnerHTML(), PHP_EOL;
echo 'Первый ребенок: ', $div->getFirstChild()->getNodeName(), PHP_EOL;
```

Код выведет:

```text
До: <h2 />
После: <span>Новый</span>
Первый ребенок: #text
```

## Смотрите также

- [Получить разметку детей Node::getInnerHTML](get-inner-html.md)
- [Удалить ребенка Node::removeChild](remove-child.md)
