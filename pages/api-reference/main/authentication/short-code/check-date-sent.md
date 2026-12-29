---
title: Проверить возможность повторной отправки ShortCode::checkDateSent
description: Метод ShortCode::checkDateSent проверяет, что с прошлой отправки кода прошло не меньше 60 секунд, и возвращает интервалы в данных результата.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ShortCode::checkDateSent` проверяет, что код можно отправить пользователю еще раз. Отправить код повторно можно не чаще одного раза в 60 секунд. Вызывайте метод перед [generate](generate.md).

Сигнатура метода в классе `Bitrix\Main\Authentication\ShortCode`:

```php
public function checkDateSent()
```

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Result](../../result/index.md). Если с прошлой отправки прошло меньше 60 секунд, в результате ошибка без кода. Время отправки запоминает метод [saveDateSent](save-date-sent.md).

Данные результата `getData()` есть в любом случае.

| Ключ | Описание |
| --- | --- |
| `checkInterval` | Интервал в секундах — `600`. Если с первой отправки прошло больше, [saveDateSent](save-date-sent.md) сбрасывает счетчик попыток |
| `resendInterval` | Минимальный интервал между отправками в секундах — `60` |
| `secondsLeft` | Сколько секунд осталось до повторной отправки. Есть только в результате с ошибкой |
| `secondsPassed` | Сколько секунд прошло с прошлой отправки. Есть только в результате с ошибкой |

## Примеры

**Пример.** Код проверяет, можно ли отправить код пользователю с идентификатором `1`, и выводит время ожидания:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\ShortCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = (new Context())->setUserId(1);
$check = (new ShortCode($context))->checkDateSent();

if ($check->isSuccess())
{
    echo 'Code can be sent';
}
else
{
    echo 'Try again in ' . $check->getData()['secondsLeft'] . ' seconds';
}
```

Сразу после отправки код выведет:

```text
Try again in 60 seconds
```

## Смотрите также

- [ShortCode::saveDateSent](save-date-sent.md)
- [ShortCode::generate](generate.md)
- [ShortCode::getIntervals](get-intervals.md)
