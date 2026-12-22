---
title: Получить стили Element::getStyle
description: Метод Element::getStyle возвращает значение атрибута style строкой или null, если атрибута нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::getStyle` возвращает строку стилей элемента.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function getStyle()
```

## Возвращаемое значение

Строка из атрибута `style` или `null`, если атрибута нет.

## Особенности

- Метод не разбирает стили: CSS-правила приходят одной строкой, как записаны в атрибуте.
- Отдельные свойства читают и меняют методами [StyleInliner::getStyle](../style-inliner/get-style.md) и [StyleInliner::setStyle](../style-inliner/set-style.md).

## Примеры

**Пример.** Код читает стили до и после установки:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'Без атрибута: ', var_export($div->getStyle(), true), PHP_EOL;

$div->setStyle('color: red');

echo 'С атрибутом: ', $div->getStyle(), PHP_EOL;
```

Код выведет:

```text
Без атрибута: NULL
С атрибутом: color: red
```

## Смотрите также

- [Задать стили Element::setStyle](set-style.md)
- [Получить классы Element::getClassName](get-class-name.md)
