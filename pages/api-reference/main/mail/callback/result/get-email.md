---
title: Получить адрес получателя Result::getEmail
description: Метод Result::getEmail возвращает адрес получателя из результата доставки или null, если адрес не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::getEmail` возвращает адрес получателя, по которому сервис отправки сообщил статус доставки. Контроллер записывает сюда адрес уведомления после проверки объектом `Address`.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function getEmail()
```

## Возвращаемое значение

Метод возвращает значение свойства `email`, которое записал [setEmail](set-email.md). До первого вызова сеттера свойство не заполнено, и метод возвращает `null`.

## Примеры

**Пример.** Код проверяет адрес у нового результата, затем задает его и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
var_dump($result->getEmail());

$result->setEmail('demo@example.ru');
echo $result->getEmail() . PHP_EOL;
```

Код выведет:

```text
NULL
demo@example.ru
```

## Смотрите также

- [setEmail](set-email.md)
- [isBlacklistable](is-blacklistable.md)
