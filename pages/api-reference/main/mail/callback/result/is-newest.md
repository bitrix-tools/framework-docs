---
title: Проверить, что результат новее даты Result::isNewest
description: Метод Result::isNewest сравнивает время отправки результата с датой или числом. С датой метод сравнивает метку времени, с числом — время отправки в секундах, с остальными значениями возвращает true.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::isNewest` проверяет, что результат получен позже указанной даты. Так обработчик решает, стоит ли обновлять статус письма более старым уведомлением.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function isNewest($dateSent)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| dateSent\* | `\Bitrix\Main\Type\DateTime`\|`int` | Дата для сравнения. Объект `DateTime` сравнивается меткой времени, число — временем отправки в секундах |

## Возвращаемое значение

Метод возвращает `true`, если результат новее указанной даты, и `false`, если время отправки совпадает с ней или раньше.

## Особенности

Время отправки хранится в секундах. Контроллер записывает в него поле `completedAt` уведомления, приведенное к целому числу, а свойство до первого вызова [setDateSent](set-date-sent.md) равно нулю.

С объектом `DateTime` метод сравнивает метку времени объекта с временем отправки. Число метод приводит к целому типу, поэтому строка из цифр тоже подходит. Любое другое значение не сравнивается: метод возвращает `true`, то есть считает результат новым.

## Примеры

**Пример.** Код задает время отправки и сравнивает результат с более поздним числом, с тем же числом, с датой и со строкой, которая не является числом:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;
use Bitrix\Main\Type\DateTime;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setDateSent(1700000000);

var_dump($result->isNewest(1700000100));
var_dump($result->isNewest(1700000000));
var_dump($result->isNewest(DateTime::createFromTimestamp(1700000200)));
var_dump($result->isNewest('unknown'));
```

Код выведет:

```text
bool(true)
bool(false)
bool(true)
bool(true)
```

## Смотрите также

- [getDateSent](get-date-sent.md)
- [setDateSent](set-date-sent.md)
