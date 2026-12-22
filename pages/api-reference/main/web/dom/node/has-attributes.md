---
title: Проверить наличие атрибутов Node::hasAttributes
description: Метод Node::hasAttributes возвращает true, если у узла есть хотя бы один атрибут; у текста и комментария атрибутов не бывает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::hasAttributes` проверяет, есть ли у узла атрибуты.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function hasAttributes()
```

## Возвращаемое значение

`true` — атрибуты есть, `false` — атрибутов нет или узел их не хранит.

## Особенности

- У узлов без атрибутов свойство равно `null`, и метод сразу возвращает `false`. Так ведут себя текстовые узлы, комментарии и документ.
- У элемента список атрибутов создается конструктором пустым, поэтому до первого атрибута метод тоже возвращает `false`.
- При пустом значении атрибута, например `value=""`, атрибут существует и метод возвращает `true`.

## Примеры

**Пример.** Код проверяет элемент до и после добавления атрибута и текстовый узел:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'До атрибутов: ', var_export($div->hasAttributes(), true), PHP_EOL;

$div->setAttribute('id', 'order');

echo 'С атрибутом: ', var_export($div->hasAttributes(), true), PHP_EOL;
echo 'У текста: ', var_export($document->createTextNode('Принят')->hasAttributes(), true), PHP_EOL;
```

Код выведет:

```text
До атрибутов: false
С атрибутом: true
У текста: false
```

## Смотрите также

- [Получить атрибуты Node::getAttributes](get-attributes.md)
- [Element — элемент HTML](../element/index.md)
