---
title: Создать иконку Icon::__construct
description: Конструктор Grid\Column\UI\Icon создает иконку заголовка колонки по адресу картинки и необязательной подписи.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Icon::__construct` создает объект иконки заголовка колонки. Конструктор вызывается и при передаче адреса в ключе `iconUrl` массива параметров [колонки](../../column/construct.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Icon`:

```php
public function __construct(string $url, ?string $title = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Адрес картинки иконки |
| title | `string` | Подпись иконки. Попадает в атрибуты `title` и `alt` картинки. По умолчанию — `null`, тогда атрибуты пустые |

## Возвращаемое значение

Конструктор не возвращает значение.

## Особенности

Конструктор записывает аргументы в свойства без проверок и преобразований. Пустая строка в аргументе `url` допустима, картинку с таким адресом шаблон компонента не выводит.

## Примеры

**Пример.** Код создает иконки с подписью и без подписи:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Icon;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$withoutTitle = new Icon('/upload/demo/price.svg');
$withTitle = new Icon('/upload/demo/price.svg', 'Цена');

var_dump($withoutTitle->getUrl());
var_dump($withoutTitle->getTitle());
var_dump($withTitle->getTitle());
```

Код выведет:

```text
string(22) "/upload/demo/price.svg"
NULL
string(8) "Цена"
```

## Смотрите также

- [Icon::setUrl](set-url.md)
- [Icon::setTitle](set-title.md)
- [Grid\Column\Column](../../column/index.md)
