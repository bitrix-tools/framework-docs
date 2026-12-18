---
title: Получить тело части методом Part::getBody
description: Метод Part::getBody возвращает тело части без кодирования, а для части без тела возвращает пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::getBody` возвращает тело части в том виде, в котором его записал [setBody](set-body.md). Кодирование и разбиение на строки метод не выполняет.

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function getBody()
```

## Возвращаемое значение

Метод возвращает строку с телом части. Если тело не задавали, метод возвращает пустую строку.

## Особенности

Готовое для письма тело собирает [toStringBody](to-string-body.md). Метод `getBody` возвращает исходный текст, поэтому на нем нельзя проверять кодировку и переносы строк.

## Примеры

**Пример.** Код читает тело заполненной и пустой части:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = (new Part())->setBody('Заказ №42 принят');

var_dump($part->getBody());
var_dump((new Part())->getBody());
```

Код выведет:

```text
string(29) "Заказ №42 принят"
string(0) ""
```

## Смотрите также

- [setBody](set-body.md)
- [toStringBody](to-string-body.md)
