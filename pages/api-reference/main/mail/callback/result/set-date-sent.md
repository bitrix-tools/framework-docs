---
title: Задать время отправки Result::setDateSent
description: Метод Result::setDateSent записывает время отправки письма и не приводит значение к целому типу, хотя контроллер передает секунды.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setDateSent` записывает время отправки письма. Контроллер передает сюда поле `completedAt` уведомления сервиса отправки.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function setDateSent($dateSent)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| dateSent\* | `int` | Время отправки в секундах. Приведение типа в методе нет |

## Возвращаемое значение

Метод возвращает объект `Result`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сохраняет значение как есть: приведение к целому типу делает контроллер, когда читает поле уведомления. Если передать в метод строку, она останется строкой и вернется из [getDateSent](get-date-sent.md) строкой.

## Примеры

**Пример.** Код записывает время отправки числом и строкой и показывает, что тип сохраняется:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setDateSent(1700000000);
var_dump($result->getDateSent());

$result->setDateSent('1700000001');
var_dump($result->getDateSent());
```

Код выведет:

```text
int(1700000000)
string(10) "1700000001"
```

## Смотрите также

- [getDateSent](get-date-sent.md)
- [isNewest](is-newest.md)
