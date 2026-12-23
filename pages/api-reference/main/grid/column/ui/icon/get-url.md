---
title: Получить адрес картинки Icon::getUrl
description: Метод Grid\Column\UI\Icon::getUrl возвращает адрес картинки иконки заголовка колонки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Icon::getUrl` возвращает адрес картинки, который хранит объект иконки. Компонент `main.ui.grid` передает результат метода в ключ заголовка `iconUrl`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Icon`:

```php
public function getUrl(): string
```

## Возвращаемое значение

Метод возвращает адрес, сохраненный конструктором или методом [setUrl](set-url.md), без преобразований.

## Примеры

**Пример.** Код выводит адрес картинки до и после замены:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Icon;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$icon = new Icon('/upload/demo/price.svg');

var_dump($icon->getUrl());

$icon->setUrl('/upload/demo/sum.svg');

var_dump($icon->getUrl());
```

Код выведет:

```text
string(22) "/upload/demo/price.svg"
string(20) "/upload/demo/sum.svg"
```

## Смотрите также

- [Icon::setUrl](set-url.md)
- [Icon::getTitle](get-title.md)
