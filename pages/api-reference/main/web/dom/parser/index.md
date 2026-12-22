---
title: Parser — база парсеров HTML
description: Абстрактный класс Bitrix\Main\Web\DOM\Parser задает контракт парсера HTML для DOM-документа. Реализация — HtmlParser.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\DOM`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Parser` — абстрактная база парсеров HTML для документа [Document](../document/index.md). Наследник разбирает строку HTML в узлы документа и собирает HTML обратно из узлов.

Своих экземпляров класс не имеет: объект создают от наследника. Единственная реализация в ядре — `Bitrix\Main\Web\DOM\HtmlParser`, страницы у нее нет.

Документ работает с парсером через [Document::getParser](../document/get-parser.md) и [Document::setParser](../document/set-parser.md). Методы узлов [Node::getOuterHTML](../node/get-outer-html.md), [Node::getInnerHTML](../node/get-inner-html.md) и [Node::setInnerHTML](../node/set-inner-html.md) вызывают у парсера [getSource](get-source.md) и [parse](parse.md).

Настройки парсера хранит объект `Bitrix\Main\Web\DOM\ParserConfig`. Своей страницы у класса настроек нет, реализация `HtmlParser` создает `HtmlParserConfig`, но при разборе и сборке его не использует.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getHtmlParser](get-html-parser.md) | Возвращает общий парсер HTML | |
| [setConfig](set-config.md) | Задает настройки парсера | |
| [getConfig](get-config.md) | Возвращает настройки парсера | |
| [parse](parse.md) | Разбирает HTML и добавляет узлы в переданный узел | |
| [getSource](get-source.md) | Возвращает HTML узла | |

## Реализации {#implementations}

| Класс | Собственные методы |
| --- | --- |
| `Bitrix\Main\Web\DOM\HtmlParser` | `storePHP`, `restorePHP`, `commentPHP` |

## Смотрите также

- [Document](../document/index.md)
- [Node](../node/index.md)
- [Document::getParser](../document/get-parser.md)
