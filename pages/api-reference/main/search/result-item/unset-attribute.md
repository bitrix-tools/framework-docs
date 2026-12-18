---
title: Удалить атрибут элемента ResultItem::unsetAttribute
description: Метод ResultItem::unsetAttribute удаляет атрибут элемента результата поиска по имени.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::unsetAttribute` удаляет атрибут по имени. Если атрибута нет, метод ничего не меняет и не выбрасывает исключение.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function unsetAttribute($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя атрибута |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `ResultItem`, чтобы продолжить цепочку вызовов.

## Примеры

**Пример.** Код удаляет один атрибут и выводит оставшиеся:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Kilogram', '/units/kg/'))
    ->setAttributes(['code' => 'kg', 'precision' => 3])
    ->unsetAttribute('precision')
    ->unsetAttribute('missing')
;

echo json_encode($item->getAttributes());
```

Код выведет `{"code":"kg"}`.

## Смотрите также

- [ResultItem::setAttribute](set-attribute.md)
- [ResultItem::getAttributes](get-attributes.md)
