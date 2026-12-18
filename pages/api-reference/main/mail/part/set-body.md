---
title: Задать тело части методом Part::setBody
description: Метод Part::setBody записывает тело части без кодирования и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::setBody` записывает тело части. Второго аргумента у метода нет, поэтому кодировку задает заголовок `Content-Transfer-Encoding`, а применяет его [toStringBody](to-string-body.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function setBody($body)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| body\* | `string` | Задает тело части. Значение сохраняется как передали |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Метод не кодирует и не разбивает тело на строки. Значение [getBody](get-body.md) возвращает ровно то, что записал метод.

Повторный вызов заменяет тело целиком.

## Примеры

**Пример.** Код записывает тело и проверяет, что оно сохранено без изменений:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = new Part();

$result = $part->setBody('Заказ №42 принят');

var_dump($result === $part);
var_dump($part->getBody());
var_dump(strlen($part->getBody()));
```

Код выведет:

```text
bool(true)
string(29) "Заказ №42 принят"
int(29)
```

## Смотрите также

- [getBody](get-body.md)
- [toStringBody](to-string-body.md)
- [addHeader](add-header.md)
