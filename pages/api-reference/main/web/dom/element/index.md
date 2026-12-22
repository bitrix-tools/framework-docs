---
title: Element — элемент HTML
description: 'Класс Bitrix\Main\Web\DOM\Element описывает элемент дерева HTML: тег, идентификатор, классы, стили, имя поля и атрибуты.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\DOM`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс описывает элемент дерева, которое строит [Document](../document/index.md). Элементы возвращают поиск по документу, создание методом `createElement` и обход детей, поэтому в прикладном коде работают именно с ними.

Через класс меняют разметку: атрибуты, классы и стили элемента. Свойства самого дерева — детей, родителя, разметку — описывает базовый класс [Node](../node/index.md).

Элемент создают у документа: `Document::createElement` записывает в него документ-владельца. Элемент, созданный оператором `new`, документа не имеет, и запись атрибутов у него прерывается ошибкой PHP.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getTagName](get-tag-name.md) | Возвращает имя тега | |
| [getId](get-id.md) | Возвращает значение атрибута `id` | |
| [setId](set-id.md) | Задает атрибут `id` | |
| [getName](get-name.md) | Возвращает значение атрибута `name` | |
| [setName](set-name.md) | Задает атрибут `name` | |
| [getStyle](get-style.md) | Возвращает строку стилей | |
| [setStyle](set-style.md) | Задает строку стилей | |
| [getClassName](get-class-name.md) | Возвращает строку классов | |
| [setClassName](set-class-name.md) | Задает строку классов | |
| [getClassList](get-class-list.md) | Возвращает классы массивом | |
| [setClassList](set-class-list.md) | Задает классы массивом | |
| [getParentElement](get-parent-element.md) | Возвращает `null`, значение не заполняется | |
| [getAttributesArray](get-attributes-array.md) | Возвращает атрибуты массивом | |
| [setAttributeNode](set-attribute-node.md) | Записывает узел атрибута | |
| [getAttributeNode](get-attribute-node.md) | Возвращает узел атрибута | |
| [removeAttributeNode](remove-attribute-node.md) | Удаляет узел атрибута | |
| [setAttribute](set-attribute.md) | Задает значение атрибута | |
| [hasAttribute](has-attribute.md) | Проверяет наличие атрибута | |
| [getAttribute](get-attribute.md) | Возвращает значение атрибута | |
| [removeAttribute](remove-attribute.md) | Удаляет атрибут по имени | |

## Реализация методов базового класса {#implemented-methods}

Класс наследует абстрактный класс `Bitrix\Main\Web\DOM\Node`.

| Метод | Особенность реализации |
| --- | --- |
| `__construct` | Приводит имя тега к верхнему регистру и записывает его и в имя узла, и в тег. Готовит пустой список атрибутов |
| `getTextContent` | Склеивает содержимое детей и пропускает комментарии и инструкции обработки. У элемента текст собирается из дерева, а не хранится в узле |

## Унаследованные методы {#inherited-methods}

Методы `getNodeType`, `getNodeName`, `getParentNode`, `getChildNodes`, `getChildNodesArray`, `hasChildNodes`, `getFirstChild`, `getLastChild`, `appendChild`, `insertBefore`, `removeChild`, `getInnerHTML`, `setInnerHTML`, `getOuterHTML`, `querySelector`, `querySelectorAll`, `closest`, `isEqual` и `toArray` работают как в классе `Node`. Их описание — на странице [Node](../node/index.md).

## Особенности

- Элемент без документа не принимает атрибуты: `setAttribute` и все методы, которые на нем построены, прерываются ошибкой PHP с текстом `Call to a member function createAttribute() on null`.
- Имена атрибутов хранятся в нижнем регистре: к нему их приводят и разбор разметки, и `setAttribute`. При поиске регистр важен, поэтому атрибут ищут строчными буквами.

## Примеры

**Пример.** Код разбирает разметку и выводит тег, классы, стили и текст элемента:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML(
    '<div id="order" class="card  active" style="color: red">'
    . '<h2>Заказ №42</h2><!-- служебное --><p>Принят</p></div>'
);

$div = $document->getElementById('order');

echo 'Тег: ', $div->getTagName(), PHP_EOL;
echo 'Классы: ', json_encode($div->getClassList()), PHP_EOL;
echo 'Стили: ', $div->getStyle(), PHP_EOL;
echo 'Текст: ', $div->getTextContent(), PHP_EOL;
```

Код выведет:

```text
Тег: DIV
Классы: ["card","","active"]
Стили: color: red
Текст: Заказ №42Принят
```

Двойной пробел в атрибуте `class` дает пустой элемент в списке классов, а комментарий в текст не попадает.

## Смотрите также

- [Node — базовый узел дерева HTML](../node/index.md)
- [Document — разбор и сборка HTML](../document/index.md)
