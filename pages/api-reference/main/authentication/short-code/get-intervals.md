---
title: Получить интервалы кода ShortCode::getIntervals
description: Метод ShortCode::getIntervals возвращает интервал сброса попыток и минимальный интервал между отправками кода в секундах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ShortCode::getIntervals` возвращает интервалы, которые действуют для кода. Используйте его, чтобы показать в форме время до повторной отправки. Метод статический, объект кода и пользователь для него не нужны.

Метод доступен с версии 26.1300.100 модуля `main`.

Сигнатура метода в классе `Bitrix\Main\Authentication\ShortCode`:

```php
public static function getIntervals(): array
```

## Возвращаемое значение

Метод возвращает массив `array`.

| Ключ | Описание |
| --- | --- |
| `checkInterval` | Интервал в секундах — `600`. Если с первой отправки прошло больше, [saveDateSent](save-date-sent.md) сбрасывает счетчик попыток |
| `resendInterval` | Минимальный интервал между отправками в секундах — `60` |

## Особенности

Метод не проверяет, когда код отправили пользователю. Чтобы узнать, сколько секунд осталось до повторной отправки, вызовите [checkDateSent](check-date-sent.md).

## Примеры

**Пример.** Код выводит минимальный интервал между отправками:

```php
<?php
use Bitrix\Main\Authentication\ShortCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$intervals = ShortCode::getIntervals();

echo 'Resend is available in ' . $intervals['resendInterval'] . ' seconds';
```

Код выведет:

```text
Resend is available in 60 seconds
```

## Смотрите также

- [ShortCode::checkDateSent](check-date-sent.md)
- [ShortCode::saveDateSent](save-date-sent.md)
