---
title: Найти первый элемент по классу Document::getElementByClassName
description: Метод Document::getElementByClassName возвращает первый элемент документа с заданным CSS-классом или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::getElementByClassName` находит первый элемент с заданным классом. Метод вызывает [getElementsByClassName](get-elements-by-class-name.md) с ограничением в один элемент и берет первый результат.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function getElementByClassName($className)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| className\* | `string` или `array` | Задает класс. Массив задает несколько классов, у элемента должны быть все |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Web\DOM\Element](../element/index.md) или `null`, если элемента нет.

## Особенности

- Правила сравнения классов описаны на странице [getElementsByClassName](get-elements-by-class-name.md).

## Примеры

**Пример.** Код находит первую ссылку с классом `link`:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="news"><h2 class="title">Новости</h2><a href="/news/1/" class="link">Первая</a><a href="/news/2/" class="link hot" name="top">Вторая</a></div>');

$link = $document->getElementByClassName('link');

echo $link ? $link->getTextContent() : 'не найден';
```

Код выведет `Первая`.

## Смотрите также

- [Document::getElementsByClassName](get-elements-by-class-name.md)
