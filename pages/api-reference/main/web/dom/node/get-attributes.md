---
title: Получить атрибуты Node::getAttributes
description: Метод Node::getAttributes возвращает список атрибутов узла в виде «имя => Attr», а у текста, комментария и документа — null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getAttributes` возвращает атрибуты узла.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getAttributes()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| Массив «имя => `Attr`» | У элемента есть атрибуты. `Attr` — узел атрибута, у него есть методы `getName` и `getValue` |
| Пустой массив | Элемент создан, но атрибутов еще нет |
| `null` | У узла атрибутов не бывает: текст, комментарий, документ |

## Особенности

- Добавление и удаление элементов в полученном массиве не меняет узел. Объекты `Attr` в массиве те же, что в элементе, поэтому вызов `setValue` у них меняет атрибут.
- Ключи массива — имена атрибутов в нижнем регистре.
- Значение атрибута читают у объекта `Attr` методом `getValue`, а не напрямую из массива.

## Примеры

**Пример.** Код задает два атрибута и выводит их имена и значение:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->setAttribute('id', 'order');
$div->setAttribute('class', 'card');

$attributes = $div->getAttributes();

echo 'Атрибутов: ', count($attributes), PHP_EOL;
echo 'Имена: ', implode(',', array_keys($attributes)), PHP_EOL;
echo 'Значение id: ', $attributes['id']->getValue(), PHP_EOL;
echo 'У текста: ', var_export($document->createTextNode('Принят')->getAttributes(), true), PHP_EOL;
```

Код выведет:

```text
Атрибутов: 2
Имена: id,class
Значение id: order
У текста: NULL
```

## Смотрите также

- [Проверить наличие атрибутов Node::hasAttributes](has-attributes.md)
- [Получить разметку узла Node::getOuterHTML](get-outer-html.md)
