---
title: Получить время отправки Result::getDateSent
description: Метод Result::getDateSent возвращает время отправки письма в секундах. До первого вызова сеттера значение равно нулю.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::getDateSent` возвращает время отправки письма, которое указал сервис отправки. По нему метод [isNewest](is-newest.md) решает, новее ли результат указанной даты.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function getDateSent()
```

## Возвращаемое значение

Метод возвращает значение свойства `dateSent`, которое записал [setDateSent](set-date-sent.md). Свойство объявлено со значением `0`, поэтому до первого вызова сеттера метод возвращает `0`, а не `null`.

## Особенности

Метод не приводит значение к целому типу и возвращает ровно то, что записал сеттер. Контроллер записывает поле `completedAt` уведомления, приведенное к целому числу.

## Примеры

**Пример.** Код проверяет время отправки у нового результата, затем задает его и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
var_dump($result->getDateSent());

$result->setDateSent(1700000000);
var_dump($result->getDateSent());
```

Код выведет:

```text
int(0)
int(1700000000)
```

## Смотрите также

- [setDateSent](set-date-sent.md)
- [isNewest](is-newest.md)
