---
title: Найти элементы по значению атрибута Document::getElementsByAttr
description: Метод Document::getElementsByAttr возвращает элементы документа, у которых атрибут равен заданному значению.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::getElementsByAttr` находит элементы, у которых атрибут равен заданному значению. На нем построены [getElementById](get-element-by-id.md) и [getElementsByName](get-elements-by-name.md).

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function getElementsByAttr($attrName, $attrValue = null, $limit = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| attrName\* | `string` | Задает имя атрибута. Регистр не важен, метод приводит имя к нижнему регистру |
| attrValue | `string` | Задает значение атрибута. По умолчанию — `null` |
| limit | `int` | Задает примерное число элементов. По умолчанию — `0`, без ограничения |

Типы в таблице описывают назначение аргументов. Сигнатура PHP их не объявляет.

## Возвращаемое значение

Метод возвращает массив найденных элементов в порядке их следования в документе. Если элементов нет, метод возвращает пустой массив. Код метода предусматривает объект `NodeList` при `Node::$isNodeListAsArray`, равном `false`, но этот режим не работает. Документ в нем не создается, конструктор выбрасывает `\TypeError`.

## Особенности

- Значение сравнивается строго, с учетом типа и регистра. Число `5` не совпадет с атрибутом `data-id="5"`, передавайте строку.
- Метод не ищет по наличию атрибута. Со значением `null` по умолчанию метод не найдет ни одного элемента. Элементы с пустым значением атрибута или значением `0` метод тоже не находит.
- Ограничение `limit` нестрогое. Метод может вернуть больше элементов, если первое совпадение вложено глубже следующих. Нужное число элементов возьмите из результата сами.
- Метод ищет среди потомков документа на всех уровнях вложенности, в порядке следования в разметке.

## Примеры

**Пример.** Код находит ссылки по адресу:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="news"><h2 class="title">Новости</h2><a href="/news/1/" class="link">Первая</a><a href="/news/2/" class="link hot" name="top">Вторая</a></div>');

$links = $document->getElementsByAttr('href', '/news/2/');

echo count($links) . ' ' . $links[0]->getTextContent();
```

Код выведет `1 Вторая`.

## Смотрите также

- [Document::getElementById](get-element-by-id.md)
- [Document::getElementsByName](get-elements-by-name.md)
