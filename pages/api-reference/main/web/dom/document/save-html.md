---
title: Собрать HTML документа или узла Document::saveHTML
description: Метод Document::saveHTML собирает строку HTML из всего документа или из одного узла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::saveHTML` собирает HTML из узлов документа. Без аргумента метод возвращает весь документ, с аргументом — разметку узла вместе с его собственным тегом.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function saveHTML(?Node $node = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| node | [Bitrix\Main\Web\DOM\Node](../node/index.md) или `null` | Задает узел, разметку которого нужно получить. По умолчанию — `null`, метод собирает весь документ |

## Возвращаемое значение

Метод возвращает строку HTML. Для пустого документа — пустую строку.

## Особенности

- Метод собирает разметку заново, а не возвращает исходную строку. Имена тегов выводятся в нижнем регистре, значения атрибутов — в двойных кавычках.
- Текст метод экранирует вместе с кавычками, например `&` становится `&amp;`, `<` — `&lt;`, а `"` — `&quot;`. Текст внутри `SCRIPT` и `STYLE` выводится без экранирования.
- Элемент без дочерних узлов выводится как одиночный тег, например `<div />`. Так выводится пустой элемент из [createElement](create-element.md). Пустой элемент из разобранной строки, например `<div></div>`, сохраняет закрывающий тег.
- Объявление `<!DOCTYPE>` метод не выводит.
- Унаследованный метод `getOuterHTML` у документа возвращает пустую строку. HTML документа получайте методом `saveHTML`.

## Примеры

**Пример.** Код меняет атрибут ссылки и выводит ее разметку:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="news"><h2 class="title">Новости</h2><a href="/news/1/" class="link">Первая</a><a href="/news/2/" class="link hot" name="top">Вторая</a></div>');

$link = $document->getElementsByName('top')[0];
$link->setAttribute('href', '/news/?id=2&sort=date');

echo $document->saveHTML($link);
```

Код выведет `<a href="/news/?id=2&amp;sort=date" class="link hot" name="top">Вторая</a>`.

## Смотрите также

- [Document::loadHTML](load-html.md)
