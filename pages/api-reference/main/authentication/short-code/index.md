---
title: ShortCode — шестизначный код для входа по почте
description: Класс Bitrix\Main\Authentication\ShortCode создает и проверяет шестизначный код, который пользователь получает по почте и вводит для входа или подтверждения действия.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Authentication`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ShortCode` создает шестизначный код и проверяет код, который ввел пользователь. Так ядро выполняет вход по коду из письма, способ входа в этом случае — `Method::EmailCode`.

Код привязан к пользователю и действует ограниченное время. Число отправок и попыток ввода ограничено.

Код отправляют и проверяют на разных хитах:

1. Отправить код. Метод [checkDateSent](check-date-sent.md) проверяет, что с прошлой отправки прошло не меньше 60 секунд. Метод [generate](generate.md) создает код, ваш код отправляет его пользователю, а метод [saveDateSent](save-date-sent.md) запоминает время отправки.
2. Проверить код. Метод [verify](verify.md) сравнивает введенный код с ожидаемым и считает попытки. Пример проверки и авторизации — на странице метода.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект кода для пользователя из контекста | |
| [generate](generate.md) | Возвращает шестизначный код | |
| [verify](verify.md) | Проверяет код, который ввел пользователь | |
| [checkDateSent](check-date-sent.md) | Проверяет, что код можно отправить повторно | |
| [saveDateSent](save-date-sent.md) | Запоминает время отправки кода | |
| [getIntervals](get-intervals.md) | Возвращает интервалы сброса попыток и повторной отправки | 26.1300.100 |
| [getUser](get-user.md) | Возвращает пользователя, для которого создан код | |
| [deleteByUser](delete-by-user.md) | Удаляет коды пользователя | |

## Константы {#constants}

Константы доступны с версии 26.1300.100 модуля `main`.

| Константа | Значение | Описание |
| --- | --- | --- |
| `CHECK_INTERVAL` | `300` | Половина интервала в секундах, после которого сбрасывается счетчик попыток. Полный интервал возвращает [getIntervals](get-intervals.md) |
| `RESEND_INTERVAL` | `60` | Минимальный интервал между отправками кода в секундах |

## Отправить код {#send}

**Пример.** Код отправляет пользователю с идентификатором `1` письмо с кодом по почтовому событию `USER_CODE_REQUEST`:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\ShortCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$userId = 1;
$context = (new Context())->setUserId($userId);
$shortCode = new ShortCode($context);

$check = $shortCode->checkDateSent();

if ($check->isSuccess())
{
    $code = $shortCode->generate();

    CUser::SendUserInfo($userId, SITE_ID, '', true, 'USER_CODE_REQUEST', $code);

    $shortCode->saveDateSent();

    echo 'Code is sent';
}
else
{
    echo 'Try again in ' . $check->getData()['secondsLeft'] . ' seconds';
}
```

Если запустить код повторно сразу после отправки, он выведет:

```text
Try again in 60 seconds
```

## Смотрите также

- [Context](../context/index.md)
- [Method](../method/index.md)
