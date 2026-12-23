---
title: Задать адрес картинки Icon::setUrl
description: Метод Grid\Column\UI\Icon::setUrl заменяет адрес картинки иконки заголовка колонки и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Icon::setUrl` заменяет адрес картинки, который хранит объект иконки. Метод вызывается, когда картинку нужно сменить после создания иконки.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Icon`:

```php
public function setUrl(string $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Новый адрес картинки. Пустая строка оставляет заголовок без картинки |

## Возвращаемое значение

Метод возвращает тот же объект `Icon`, поэтому вызовы можно объединять в цепочку.

## Примеры

**Пример.** Код заменяет адрес картинки и проверяет, что метод вернул тот же объект:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Icon;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$icon = new Icon('/upload/demo/price.svg');
$result = $icon->setUrl('/upload/demo/sum.svg');

var_dump($result === $icon);
var_dump($icon->getUrl());
```

Код выведет:

```text
bool(true)
string(20) "/upload/demo/sum.svg"
```

## Смотрите также

- [Icon::getUrl](get-url.md)
- [Icon::setTitle](set-title.md)
