---
title: Document — разбор и сборка HTML
description: Класс Bitrix\Main\Web\DOM\Document разбирает строку HTML в дерево узлов, ищет элементы по id, классу, тегу и атрибутам, создает новые узлы и собирает HTML обратно.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\DOM`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Document` нужен, чтобы изменить HTML на сервере — найти элементы, поменять атрибуты, добавить или удалить узлы и получить разметку обратно. Например, с его помощью класс [StyleInliner](../style-inliner/index.md) модуля `main` переносит CSS в атрибуты `style` для писем, а модуль `landing` обрабатывает разметку блоков.

Порядок работы:

1. Создайте документ и разберите HTML методом [loadHTML](load-html.md).
2. Найдите элементы методами `getElementById`, `getElementsByTagName`, `getElementsByClassName` и `getElementsByAttr` или селектором CSS через `querySelectorAll`.
3. Измените элементы методами `setAttribute`, `appendChild`, `removeChild` и `setInnerHTML`, создайте новые узлы методами `create*`.
4. Получите HTML методом [saveHTML](save-html.md).

Класс не основан на расширении PHP `dom`. Разбор выполняет `HtmlParser` ядра. Парсер не исправляет разметку по правилам HTML5 и не добавляет `HTML`, `HEAD` и `BODY`. Подробности — на странице [loadHTML](load-html.md).

Методы поиска возвращают обычные массивы. Это задает статическое свойство [Node::$isNodeListAsArray](../node/index.md), по умолчанию `true`. Не меняйте его, режим `false` не работает.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [loadHTML](load-html.md) | Разбирает строку HTML и добавляет узлы в документ | |
| [saveHTML](save-html.md) | Собирает HTML всего документа или одного узла | |
| [getQueryEngine](get-query-engine.md) | Возвращает движок поиска узлов | |
| [setQueryEngine](set-query-engine.md) | Задает движок поиска узлов | |
| [getParser](get-parser.md) | Возвращает парсер документа | |
| [setParser](set-parser.md) | Задает парсер документа | |
| [adoptNode](adopt-node.md) | Переносит узел из другого документа | |
| [createElement](create-element.md) | Создает элемент с заданным тегом | |
| [createAttribute](create-attribute.md) | Создает узел атрибута | |
| [createComment](create-comment.md) | Создает узел комментария | |
| [createTextNode](create-text-node.md) | Создает текстовый узел | |
| [createDocumentFragment](create-document-fragment.md) | Выбрасывает исключение, метод не реализован | |
| [getElementById](get-element-by-id.md) | Находит элемент по атрибуту `id` | |
| [getElementByClassName](get-element-by-class-name.md) | Находит первый элемент с классом | |
| [getElementsByName](get-elements-by-name.md) | Находит элементы по атрибуту `name` | |
| [getElementsByAttr](get-elements-by-attr.md) | Находит элементы по значению атрибута | |
| [getElementsByTagName](get-elements-by-tag-name.md) | Находит элементы по тегу | |
| [getElementsByClassName](get-elements-by-class-name.md) | Находит элементы с классом | |
| [getDocumentElement](get-document-element.md) | Возвращает элемент `HTML` | |
| [getHead](get-head.md) | Возвращает элемент `HEAD` | |
| [getBody](get-body.md) | Возвращает элемент `BODY` | |

### Реализация методов базового класса

Класс наследует абстрактный класс [Bitrix\Main\Web\DOM\Node](../node/index.md).

| Метод | Особенность реализации |
| --- | --- |
| `__construct()` | Создает пустой документ: тип узла `Node::DOCUMENT_NODE`, имя `#document`, владелец — сам документ. Задает общий для всех документов парсер `HtmlParser` |
| `getTextContent()` | Всегда возвращает `null`. Чтобы получить текст, вызовите `getTextContent` у элемента, например у результата [getBody](get-body.md) |

### Унаследованные методы

Методы [getNodeType](../node/get-node-type.md), [getNodeName](../node/get-node-name.md), [getParentNode](../node/get-parent-node.md), [getChildNodes](../node/get-child-nodes.md), [getChildNodesArray](../node/get-child-nodes-array.md), [hasChildNodes](../node/has-child-nodes.md), [getFirstChild](../node/get-first-child.md), [getLastChild](../node/get-last-child.md), [appendChild](../node/append-child.md), [insertBefore](../node/insert-before.md), [removeChild](../node/remove-child.md), [getInnerHTML](../node/get-inner-html.md), [setInnerHTML](../node/set-inner-html.md), [querySelector](../node/query-selector.md), [querySelectorAll](../node/query-selector-all.md) и [toArray](../node/to-array.md) работают как в классе [Node](../node/index.md). Метод `appendChild` вставляет только узлы этого документа, для узла другого документа он выбрасывает `DomException`. Методы [replaceChild](../node/replace-child.md) и [toString](../node/to-string.md) не реализованы и выбрасывают `DomException`. Метод [getOuterHTML](../node/get-outer-html.md) у документа возвращает пустую строку, используйте [saveHTML](save-html.md). Метод [closest](../node/closest.md) вопреки названию ищет не среди предков, а среди потомков узла.

## Примеры

**Пример.** Код добавляет ссылкам на внешние сайты атрибут `rel`:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<p><a href="/about/">О нас</a> и <a href="https://example.ru/">партнер</a></p>');

foreach ($document->getElementsByTagName('a') as $link)
{
    if (str_starts_with((string)$link->getAttribute('href'), 'http'))
    {
        $link->setAttribute('rel', 'nofollow');
    }
}

echo $document->saveHTML();
```

Код выведет `<p><a href="/about/">О нас</a> и <a href="https://example.ru/" rel="nofollow">партнер</a></p>`.

## Смотрите также

- [Document::loadHTML](load-html.md)
- [Document::saveHTML](save-html.md)
- [StyleInliner](../style-inliner/index.md)
