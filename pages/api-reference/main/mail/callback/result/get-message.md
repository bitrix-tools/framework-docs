---
title: Получить текст сообщения Result::getMessage
description: Метод Result::getMessage возвращает текст сообщения сервиса отправки или null, если текст не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::getMessage` возвращает текст сообщения, которое сервис отправки передал вместе со статусом. Контроллер записывает сюда поле `message` уведомления.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function getMessage()
```

## Возвращаемое значение

Метод возвращает значение свойства `message`, которое записал [setMessage](set-message.md). До первого вызова сеттера свойство не заполнено, и метод возвращает `null`.

## Примеры

**Пример.** Код проверяет текст у нового результата, затем задает его и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
var_dump($result->getMessage());

$result->setMessage('Message accepted');
echo $result->getMessage() . PHP_EOL;
```

Код выведет:

```text
NULL
Message accepted
```

## Смотрите также

- [setMessage](set-message.md)
- [getDescription](get-description.md)
