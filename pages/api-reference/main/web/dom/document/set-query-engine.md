---
title: Задать движок поиска узлов Document::setQueryEngine
description: Метод Document::setQueryEngine задает документу свой движок поиска узлов вместо общего QuerySelectorEngine.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::setQueryEngine` задает движок, которым документ ищет узлы. Свой движок нужен, если поиск по умолчанию не подходит.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function setQueryEngine(QueryEngine $engine)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| engine\* | `Bitrix\Main\Web\DOM\QueryEngine` | Задает движок — объект класса, унаследованного от абстрактного `QueryEngine` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Движок используют методы `getElementsBy*`, `getElementBy*` и `closest`. Методы `querySelector` и `querySelectorAll` его не учитывают.

## Примеры

**Пример.** Код задает документу отдельный экземпляр стандартного движка:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\QuerySelectorEngine;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$engine = new QuerySelectorEngine();
$document->setQueryEngine($engine);

echo var_export($document->getQueryEngine() === $engine, true);
```

Код выведет `true`.

## Смотрите также

- [Document::getQueryEngine](get-query-engine.md)
