---
title: Получить идентификатор Element::getId
description: Метод Element::getId возвращает значение атрибута id или null, если атрибута нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::getId` возвращает идентификатор элемента из атрибута `id`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function getId()
```

## Возвращаемое значение

Строка со значением атрибута `id` или `null`, если атрибута нет.

## Особенности

- Метод читает атрибут через `getAttribute`, после разбора разметки значение — строка.
- Идентификатор ищут у документа методом `getElementById`: поиск идет по этому же атрибуту.
- Значение задают методами [setId](set-id.md) или `setAttribute`. Они не меняют тип, поэтому передавайте строку: элемент с числовым `id` метод `getElementById` не найдет.

## Примеры

**Пример.** Код читает идентификатор до и после установки:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'Без атрибута: ', var_export($div->getId(), true), PHP_EOL;

$div->setId('order');

echo 'С атрибутом: ', $div->getId(), PHP_EOL;
```

Код выведет:

```text
Без атрибута: NULL
С атрибутом: order
```

## Смотрите также

- [Задать идентификатор Element::setId](set-id.md)
- [Получить значение атрибута Element::getAttribute](get-attribute.md)
