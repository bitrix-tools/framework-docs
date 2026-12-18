---
title: Заменить атрибуты элемента ResultItem::setAttributes
description: Метод ResultItem::setAttributes заменяет все атрибуты элемента результата поиска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::setAttributes` заменяет все атрибуты элемента. Чтобы изменить один атрибут и сохранить остальные, используйте метод [setAttribute](set-attribute.md). В JSON атрибуты попадают в ключ `attributes`.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function setAttributes($attributes)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| attributes\* | `array` | Задает атрибуты. Ключи — имена атрибутов |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `ResultItem`, чтобы продолжить цепочку вызовов.

## Особенности

Метод не проверяет тип значения. Передавайте массив: если передать строку, следующий вызов [setAttribute](set-attribute.md) со строковым именем атрибута завершится ошибкой `TypeError`.

## Примеры

**Пример.** Код задает атрибут, затем заменяет все атрибуты и выводит их:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Kilogram', '/units/kg/'))
    ->setAttribute('code', 'kg')
    ->setAttributes(['precision' => 3])
;

echo json_encode($item->getAttributes());
```

Код выведет `{"precision":3}`. Атрибута `code` больше нет.

## Смотрите также

- [ResultItem::setAttribute](set-attribute.md)
- [ResultItem::getAttributes](get-attributes.md)
