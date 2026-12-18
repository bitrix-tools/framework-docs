---
title: Задать атрибут элемента ResultItem::setAttribute
description: Метод ResultItem::setAttribute задает значение атрибута элемента результата поиска по имени.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::setAttribute` задает значение одного атрибута по имени. Если атрибут с таким именем уже есть, метод заменяет значение. Остальные атрибуты метод не меняет.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function setAttribute($name, $value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя атрибута |
| value\* | `mixed` | Задает значение атрибута. Метод сохраняет значение без проверки |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает тот же объект `ResultItem`, чтобы продолжить цепочку вызовов.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `TypeError` | Атрибуты заменили строкой методом [setAttributes](set-attributes.md), а имя атрибута — строка |

## Примеры

**Пример.** Код задает атрибут дважды и выводит атрибуты:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Kilogram', '/units/kg/'))
    ->setAttribute('precision', 2)
    ->setAttribute('precision', 3)
;

echo json_encode($item->getAttributes());
```

Код выведет `{"precision":3}`.

## Смотрите также

- [ResultItem::unsetAttribute](unset-attribute.md)
- [ResultItem::setAttributes](set-attributes.md)
