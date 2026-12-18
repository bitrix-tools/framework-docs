---
title: Задать подзаголовок элемента ResultItem::setSubTitle
description: Метод ResultItem::setSubTitle задает подзаголовок элемента результата поиска — дополнительный текст к названию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::setSubTitle` задает подзаголовок элемента — дополнительный текст к названию, например статус или раздел. В JSON подзаголовок попадает в ключ `subTitle`. Задавать подзаголовок необязательно.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function setSubTitle($subTitle)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| subTitle\* | `string` | Задает подзаголовок. Метод сохраняет значение без проверки и не экранирует HTML |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `ResultItem`, чтобы продолжить цепочку вызовов.

## Примеры

**Пример.** Код задает подзаголовок и выводит данные элемента по ключу `subTitle`:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Invoice 15', '/docs/invoice/15/'))->setSubTitle('Status: draft');

echo $item['subTitle'];
```

Код выведет `Status: draft`.

## Смотрите также

- [ResultItem::getSubTitle](get-sub-title.md)
- [ResultItem::setTitle](set-title.md)
