---
title: Получить движок поиска узлов Document::getQueryEngine
description: Метод Document::getQueryEngine возвращает движок, которым документ ищет узлы. По умолчанию это QuerySelectorEngine.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::getQueryEngine` возвращает движок поиска узлов. Через него ищут элементы методы `getElementsBy*`, `getElementBy*` и `closest`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function getQueryEngine()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Web\DOM\QueryEngine`. Если движок не задан методом [setQueryEngine](set-query-engine.md), метод возвращает общий для всех документов объект `QuerySelectorEngine`.

## Особенности

- Методы `querySelector` и `querySelectorAll`, унаследованные от [Node](../node/index.md), всегда используют общий `QuerySelectorEngine` и не учитывают движок документа.

## Примеры

**Пример.** Код выводит класс движка по умолчанию:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();

echo get_class($document->getQueryEngine());
```

Код выведет `Bitrix\Main\Web\DOM\QuerySelectorEngine`.

## Смотрите также

- [Document::setQueryEngine](set-query-engine.md)
