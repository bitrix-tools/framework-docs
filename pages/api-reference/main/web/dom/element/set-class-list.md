---
title: Задать список классов Element::setClassList
description: Метод Element::setClassList склеивает массив классов через пробел и записывает их в атрибут class.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::setClassList` задает классы элемента из массива.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function setClassList(array $classList)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| classList\* | `array` | Классы в виде массива строк |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Элементы массива склеиваются одиночным пробелом, поэтому значения с пробелами внутри дадут несколько классов.
- Пустые элементы массива попадут в атрибут как лишние пробелы.
- Прежние классы заменяются целиком: метод работает через `setAttribute`.

## Примеры

**Пример.** Код задает два класса списком:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'Возврат: ', var_export($div->setClassList(['card', 'active']), true), PHP_EOL;
echo 'Классы: ', $div->getClassName(), PHP_EOL;
```

Код выведет:

```text
Возврат: NULL
Классы: card active
```

## Смотрите также

- [Получить список классов Element::getClassList](get-class-list.md)
- [Задать классы Element::setClassName](set-class-name.md)
