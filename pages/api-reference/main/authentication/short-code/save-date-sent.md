---
title: Запомнить время отправки ShortCode::saveDateSent
description: Метод ShortCode::saveDateSent запоминает время отправки кода пользователю, от которого считают интервал повторной отправки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ShortCode::saveDateSent` запоминает время, когда код отправили пользователю. От этого времени метод [checkDateSent](check-date-sent.md) считает интервал до повторной отправки. Вызывайте метод после отправки кода.

Сигнатура метода в классе `Bitrix\Main\Authentication\ShortCode`:

```php
public function saveDateSent()
```

## Возвращаемое значение

Метод всегда возвращает `true`.

## Особенности

Если с первой отправки прошло больше 600 секунд, метод считает отправку первой для нового кода и сбрасывает счетчик попыток [verify](verify.md).

## Примеры

**Пример.** Код создает код для пользователя с идентификатором `1`, отправляет его письмом и запоминает время отправки:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\ShortCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$userId = 1;
$context = (new Context())->setUserId($userId);
$shortCode = new ShortCode($context);

if ($shortCode->checkDateSent()->isSuccess())
{
    $code = $shortCode->generate();

    CUser::SendUserInfo($userId, SITE_ID, '', true, 'USER_CODE_REQUEST', $code);

    $shortCode->saveDateSent();

    echo 'Code is sent';
}
```

## Смотрите также

- [ShortCode::checkDateSent](check-date-sent.md)
- [ShortCode::generate](generate.md)
