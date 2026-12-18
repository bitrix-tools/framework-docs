---
title: Получить атрибуты элемента ResultItem::getAttributes
description: Метод ResultItem::getAttributes возвращает атрибуты элемента результата поиска — произвольные данные, которые уходят клиенту в JSON.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::getAttributes` возвращает атрибуты элемента. Атрибуты — произвольные данные элемента, которые не входят в другие поля, например код единицы измерения или размер файла.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function getAttributes()
```

## Возвращаемое значение

Метод возвращает значение, которое задали методами [setAttributes](set-attributes.md), [setAttribute](set-attribute.md) и [unsetAttribute](unset-attribute.md). Если атрибуты не задавали, метод возвращает пустой массив.

## Примеры

**Пример.** Код задает два атрибута и выводит их:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Kilogram', '/units/kg/'))
    ->setAttribute('code', 'kg')
    ->setAttribute('precision', 3)
;

echo json_encode($item->getAttributes());
```

Код выведет `{"code":"kg","precision":3}`.

## Смотрите также

- [ResultItem::setAttribute](set-attribute.md)
- [ResultItem::setAttributes](set-attributes.md)
