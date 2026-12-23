---
title: Задать подпись иконки Icon::setTitle
description: Метод Grid\Column\UI\Icon::setTitle задает подпись иконки заголовка колонки или убирает ее значением null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Icon::setTitle` задает подпись иконки, которая попадает в атрибуты `title` и `alt` картинки. Значение `null` убирает подпись. Если подписи нет, шаблон компонента подставляет в атрибуты `title` и `alt` пустую строку.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Icon`:

```php
public function setTitle(?string $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | `string` | Новая подпись иконки. Значение `null` убирает подпись |

## Возвращаемое значение

Метод возвращает тот же объект `Icon`, поэтому вызовы можно объединять в цепочку.

## Примеры

**Пример.** Код задает подпись и затем убирает ее:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Icon;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$icon = (new Icon('/upload/demo/price.svg'))->setTitle('Цена');

var_dump($icon->getTitle());

$icon->setTitle(null);

var_dump($icon->getTitle());
```

Код выведет:

```text
string(8) "Цена"
NULL
```

## Смотрите также

- [Icon::getTitle](get-title.md)
- [Icon::setUrl](set-url.md)
