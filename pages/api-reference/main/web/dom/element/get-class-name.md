---
title: Получить классы Element::getClassName
description: Метод Element::getClassName возвращает значение атрибута class строкой или null, если атрибута нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::getClassName` возвращает строку классов элемента.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function getClassName()
```

## Возвращаемое значение

Строка из атрибута `class` или `null`, если атрибута нет.

## Особенности

- Классы приходят одной строкой с теми пробелами, что стоят в атрибуте: двойной пробел сохраняется.
- Разбор на отдельные классы делает [getClassList](get-class-list.md).
- По классу ищут методы документа `getElementsByClassName` и `getElementByClassName`, а также селекторы вида `.card`.

## Примеры

**Пример.** Код читает классы до и после установки:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'Без атрибута: ', var_export($div->getClassName(), true), PHP_EOL;

$div->setClassName('card  active');

echo 'С атрибутом: ', $div->getClassName(), PHP_EOL;
```

Код выведет:

```text
Без атрибута: NULL
С атрибутом: card  active
```

## Смотрите также

- [Задать классы Element::setClassName](set-class-name.md)
- [Получить список классов Element::getClassList](get-class-list.md)
