---
title: Получить подпись иконки Icon::getTitle
description: Метод Grid\Column\UI\Icon::getTitle возвращает подпись иконки заголовка колонки или null, если подписи нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Icon::getTitle` возвращает подпись иконки. Компонент `main.ui.grid` передает результат метода в ключ заголовка `iconTitle`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Icon`:

```php
public function getTitle(): ?string
```

## Возвращаемое значение

Метод возвращает подпись, сохраненную конструктором или методом [setTitle](set-title.md). Если подписи нет, метод возвращает `null`.

## Примеры

**Пример.** Код выводит подпись у иконки с подписью и у иконки без подписи:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Icon;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$withTitle = new Icon('/upload/demo/price.svg', 'Цена');
$withoutTitle = new Icon('/upload/demo/price.svg');

var_dump($withTitle->getTitle());
var_dump($withoutTitle->getTitle());
```

Код выведет:

```text
string(8) "Цена"
NULL
```

## Смотрите также

- [Icon::setTitle](set-title.md)
- [Icon::getUrl](get-url.md)
