---
title: Задать имя узла Node::setNodeName
description: Метод Node::setNodeName записывает новое имя узла; у элемента вместе с именем меняется тег в разметке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::setNodeName` задает имя узла.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function setNodeName($a)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| a\* | `string` | Новое имя узла |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- У элемента имя узла и тег хранятся отдельно. Разметка собирается по имени узла, поэтому после `setNodeName('section')` метод [getOuterHTML](get-outer-html.md) выведет тег `section`. Метод [getTagName](../element/get-tag-name.md) вернет прежний тег.
- Регистр сохраняется таким, как передан: проверка регистра при записи не выполняется.
- Поиск по тегу идет по имени узла в верхнем регистре. Чтобы узел находился по новому тегу, передавайте имя прописными буквами: `SECTION`.
- Метод не меняет тип узла.

## Примеры

**Пример.** Код меняет имя элемента и сравнивает его с тегом:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'До: ', $div->getNodeName(), PHP_EOL;

$div->setNodeName('section');

echo 'После: ', $div->getNodeName(), PHP_EOL;
echo 'Тег: ', $div->getTagName(), PHP_EOL;
```

Код выведет:

```text
До: DIV
После: section
Тег: DIV
```

## Смотрите также

- [Получить имя узла Node::getNodeName](get-node-name.md)
- [Получить имя тега Element::getTagName](../element/get-tag-name.md)
