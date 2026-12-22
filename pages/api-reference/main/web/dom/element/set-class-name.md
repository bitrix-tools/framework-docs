---
title: Задать классы Element::setClassName
description: Метод Element::setClassName записывает строку классов в атрибут class и ничего не возвращает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::setClassName` задает атрибут `class` элемента.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function setClassName($className)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| className\* | `string` | Классы через пробел, например `card active` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод заменяет атрибут целиком, прежние классы не сохраняются.
- Строка не проверяется: лишние пробелы и пустые классы попадут в атрибут как есть.
- Для списка классов удобнее [setClassList](set-class-list.md): он сам склеивает элементы массива через пробел.

## Примеры

**Пример.** Код задает класс и выводит его строкой и списком:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'Возврат: ', var_export($div->setClassName('card'), true), PHP_EOL;
echo 'Классы: ', $div->getClassName(), PHP_EOL;
echo 'Список: ', json_encode($div->getClassList()), PHP_EOL;
```

Код выведет:

```text
Возврат: NULL
Классы: card
Список: ["card"]
```

## Смотрите также

- [Получить классы Element::getClassName](get-class-name.md)
- [Задать список классов Element::setClassList](set-class-list.md)
