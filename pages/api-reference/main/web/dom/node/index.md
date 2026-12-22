---
title: Node — базовый узел дерева HTML
description: Абстрактный класс Bitrix\Main\Web\DOM\Node описывает узел дерева HTML — тип, имя, родителя, детей, атрибуты, поиск и сборку разметки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\DOM`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс описывает общее у узлов дерева, которое строит [Document](../document/index.md): тип, имя и значение узла, связи с родителем и детьми, атрибуты, поиск по селектору и сборку разметки.

Сам класс абстрактный, объекты создают наследники. Чаще всего в работе встречается [Element](../element/index.md): его возвращают поиск и создание элементов. Узлы текста, комментария, атрибута и типа документа описывают классы `Text`, `Comment`, `Attr` и `DocumentType`.

Элемент и документ наследуют методы узла. Общие методы описаны здесь, а различия наследников — на их страницах.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getNodeType](get-node-type.md) | Возвращает тип узла | |
| [getParentNode](get-parent-node.md) | Возвращает родителя | |
| [setParentNode](set-parent-node.md) | Задает родителя | |
| [hasAttributes](has-attributes.md) | Проверяет, есть ли атрибуты | |
| [getAttributes](get-attributes.md) | Возвращает атрибуты | |
| [getNodeName](get-node-name.md) | Возвращает имя узла | |
| [setNodeName](set-node-name.md) | Задает имя узла | |
| [getNodeValue](get-node-value.md) | Возвращает значение узла | |
| [getTextContent](get-text-content.md) | Возвращает текстовое содержимое | |
| [getOwnerDocument](get-owner-document.md) | Возвращает документ узла | |
| [setOwnerDocument](set-owner-document.md) | Задает документ узла | |
| [getFirstChild](get-first-child.md) | Возвращает первого ребенка | |
| [getLastChild](get-last-child.md) | Возвращает последнего ребенка | |
| [getPreviousSibling](get-previous-sibling.md) | Возвращает предыдущего соседа | |
| [getNextSibling](get-next-sibling.md) | Возвращает следующего соседа | |
| [getChildNodes](get-child-nodes.md) | Возвращает список детей | |
| [getChildNodesArray](get-child-nodes-array.md) | Возвращает детей массивом | |
| [setChildNodesArray](set-child-nodes-array.md) | Заменяет список детей | |
| [hasChildNodes](has-child-nodes.md) | Проверяет, есть ли дети | |
| [appendChild](append-child.md) | Добавляет ребенка в конец | |
| [insertBefore](insert-before.md) | Вставляет ребенка перед другим | |
| [removeChild](remove-child.md) | Удаляет ребенка | |
| [replaceChild](replace-child.md) | Выбрасывает исключение, метод не реализован | |
| [isEqual](is-equal.md) | Проверяет, что передан тот же объект | |
| [getOuterHTML](get-outer-html.md) | Возвращает разметку узла с детьми | |
| [getInnerHTML](get-inner-html.md) | Возвращает разметку детей | |
| [setInnerHTML](set-inner-html.md) | Заменяет детей разобранной разметкой | |
| [querySelectorAll](query-selector-all.md) | Находит все узлы по селектору | |
| [querySelector](query-selector.md) | Находит первый узел по селектору | |
| [closest](closest.md) | Ищет узел по селектору среди потомков | |
| [toString](to-string.md) | Выбрасывает исключение, метод реализован только у `Attr` | |
| [toArray](to-array.md) | Возвращает дерево массивом | |

## Константы типов узлов {#constants}

| Константа | Значение | Тип узла |
| --- | --- | --- |
| `ELEMENT_NODE` | 1 | Элемент |
| `ATTRIBUTE_NODE` | 2 | Атрибут |
| `TEXT_NODE` | 3 | Текст |
| `CDATA_SECTION_NODE` | 4 | Секция CDATA |
| `ENTITY_REFERENCE_NODE` | 5 | Ссылка на объект |
| `ENTITY_NODE` | 6 | Объект |
| `PROCESSING_INSTRUCTION_NODE` | 7 | Инструкция обработки |
| `COMMENT_NODE` | 8 | Комментарий |
| `DOCUMENT_NODE` | 9 | Документ |
| `DOCUMENT_TYPE_NODE` | 10 | Тип документа |
| `DOCUMENT_FRAGMENT_NODE` | 11 | Фрагмент документа |
| `NOTATION_NODE` | 12 | Объявление |

Атрибуты создают разбор разметки и метод `createAttribute`. Узел типа документа разбор не создает: `<!DOCTYPE>` он пропускает.

## Режим списков {#lists}

Статическое свойство `Node::$isNodeListAsArray` по умолчанию равно `true`: списки детей и атрибутов — обычные массивы. Не меняйте значение: режим `false` с классом `NodeList` не работает.

## Создание узла {#construct}

Конструктор `__construct` создает узел и готовит ему список детей: массив при включенном режиме списков. В прикладном коде узлы создают методами документа — `createElement`, `createTextNode`, `createComment` и `createAttribute`.

## Наследники {#implementations}

| Класс | Описание |
| --- | --- |
| [Document](../document/index.md) | Документ: корень дерева, разбор и сборка разметки |
| [Element](../element/index.md) | Элемент: тег, идентификатор, классы, атрибуты |

У остальных наследников нет своих страниц: `Text` — текстовый узел, `Comment` — комментарий, `Attr` — атрибут, `DocumentType` — тип документа.

## Примеры

**Пример.** Код разбирает разметку и выводит тип, имя и текст узлов:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="order" class="card"><h2>Заказ №42</h2><p>Принят</p></div>');

$div = $document->getElementById('order');
$text = $document->createTextNode('Принят');

echo 'Элемент: тип ', $div->getNodeType(), ', имя ', $div->getNodeName(), PHP_EOL;
echo 'Текст: тип ', $text->getNodeType(), ', значение ', $text->getNodeValue(), PHP_EOL;
echo 'Детей у элемента: ', count($div->getChildNodes()), PHP_EOL;
echo 'Текст элемента: ', $div->getTextContent(), PHP_EOL;
```

Код выведет:

```text
Элемент: тип 1, имя DIV
Текст: тип 3, значение Принят
Детей у элемента: 5
Текст элемента: Заказ №42Принят
```

Пять детей — это заголовок, абзац и три пустых текстовых узла. Разбор добавляет их, даже если между тегами нет текста.

## Смотрите также

- [Element — элемент HTML](../element/index.md)
- [Document — разбор и сборка HTML](../document/index.md)
