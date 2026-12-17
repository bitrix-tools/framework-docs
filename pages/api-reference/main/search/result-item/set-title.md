---
title: Задать название элемента ResultItem::setTitle
description: Метод ResultItem::setTitle заменяет название элемента результата поиска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::setTitle` заменяет название элемента, которое задали в конструкторе. В JSON название попадает в ключ `title`.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function setTitle($title)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| title\* | `string` | Задает название элемента. Метод сохраняет значение без проверки и не экранирует HTML |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `ResultItem`, чтобы продолжить цепочку вызовов.

## Примеры

**Пример.** Код заменяет название элемента и выводит его:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('kg', '/units/kg/'))->setTitle('Kilogram');

echo $item->getTitle();
```

Код выведет `Kilogram`.

## Смотрите также

- [ResultItem::getTitle](get-title.md)
- [ResultItem::setSubTitle](set-sub-title.md)
