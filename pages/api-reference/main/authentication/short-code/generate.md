---
title: Создать код ShortCode::generate
description: Метод ShortCode::generate возвращает шестизначный код, который пользователь вводит для входа или подтверждения действия.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ShortCode::generate` возвращает шестизначный код для пользователя. Метод не отправляет код и не запоминает время отправки. После отправки вызовите [saveDateSent](save-date-sent.md).

Сигнатура метода в классе `Bitrix\Main\Authentication\ShortCode`:

```php
public function generate()
```

## Возвращаемое значение

Метод возвращает строку `string` из шести цифр.

## Особенности

Код зависит от пользователя и текущего времени. Повторный вызов вскоре после первого возвращает тот же код.

## Примеры

**Пример.** Код создает код для пользователя с идентификатором `1`:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\ShortCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = (new Context())->setUserId(1);
$shortCode = new ShortCode($context);

echo $shortCode->generate();
```

Код выведет шесть цифр, например:

```text
358705
```

## Смотрите также

- [ShortCode::verify](verify.md)
- [ShortCode::saveDateSent](save-date-sent.md)
