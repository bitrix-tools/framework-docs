---
title: Найти элементы по классу Document::getElementsByClassName
description: Метод Document::getElementsByClassName возвращает элементы документа с заданным CSS-классом или набором классов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::getElementsByClassName` находит элементы, у которых в атрибуте `class` есть заданный класс.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function getElementsByClassName($className, $limit = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| className\* | `string` или `array` | Задает класс. Массив задает несколько классов, у элемента должны быть все |
| limit | `int` | Задает примерное число элементов. По умолчанию — `0`, без ограничения |

Типы в таблице описывают назначение аргументов. Сигнатура PHP их не объявляет.

## Возвращаемое значение

Метод возвращает массив найденных элементов в порядке их следования в документе. Если элементов нет, метод возвращает пустой массив. Код метода предусматривает объект `NodeList` при `Node::$isNodeListAsArray`, равном `false`, но этот режим не работает. Документ в нем не создается, конструктор выбрасывает `\TypeError`.

## Особенности

- Метод делит атрибут `class` по пробелу и сравнивает классы целиком с учетом регистра.
- Строка с пробелом, например `'link hot'`, не найдет ничего. Чтобы найти элемент с двумя классами, передайте массив `['link', 'hot']`.
- Ограничение `limit` нестрогое, как в [getElementsByAttr](get-elements-by-attr.md).

## Примеры

**Пример.** Код находит ссылки с классом `link` и ссылку с двумя классами:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="news"><h2 class="title">Новости</h2><a href="/news/1/" class="link">Первая</a><a href="/news/2/" class="link hot" name="top">Вторая</a></div>');

echo count($document->getElementsByClassName('link')) . ' ';
echo count($document->getElementsByClassName(['link', 'hot']));
```

Код выведет `2 1`.

## Смотрите также

- [Document::getElementByClassName](get-element-by-class-name.md)
- [Document::getElementsByAttr](get-elements-by-attr.md)
