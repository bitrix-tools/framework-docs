---
title: Проверить код OtpAlgorithm::verify
description: Абстрактный метод OtpAlgorithm::verify проверяет код пользователя и возвращает результат вместе с новыми параметрами синхронизации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OtpAlgorithm::verify` проверяет код, который ввел пользователь, и возвращает результат проверки вместе с обновленными параметрами пользователя. Метод абстрактный: каждый алгоритм проверяет код по-своему.

Сигнатура метода в классе `Bitrix\Main\Security\Mfa\OtpAlgorithm`:

```php
abstract public function verify($input, $params = null);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| input\* | `string` | Задает код, который ввел пользователь |
| params | `string` или `null` | Задает сохраненные параметры пользователя для этого алгоритма. Их возвращает [getSyncParameters](get-sync-parameters.md) или предыдущая проверка. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает массив из двух элементов:

#|
|| Ключ | Описание ||
|| `0`<br>`bool` | Признак успешной проверки: `true` — код верный, `false` — нет ||
|| `1`<br>`string` | Новые параметры пользователя для этого алгоритма, которые нужно сохранить. При неудаче реализация возвращает `null` ||
|#

## Реализации {#implementations}

**`HotpAlgorithm`.** Проверяет код по счетчику и окну проверки: перебирает несколько следующих значений счетчика. При успехе возвращает `[true, $counter + 1]`, при неудаче — `[false, null]`. Если код содержит не только цифры, бросает `Bitrix\Main\ArgumentOutOfRangeException`.

**`TotpAlgorithm`.** Считает код по времени и проверяет его с учетом смещения часов устройства и окна проверки. У метода есть третий необязательный параметр — метка времени для проверки. При успехе возвращает `[true, '<смещение>:<счетчик>']`, при неудаче — `[false, null]`. Код, который уже использовали для входа, повторно не принимает. Если код содержит не только цифры, бросает `Bitrix\Main\ArgumentOutOfRangeException`.

## Особенности

- Метод вызывается из класса `Bitrix\Security\Mfa\Otp` при проверке одноразового пароля пользователя.
- Реализации приводят аргумент `input` к строке: можно передать число.

## Примеры

**Пример.** Код проверяет верный и неверный код алгоритмом `HotpAlgorithm`:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HotpAlgorithm();
$algorithm->setSecret('12345678901234567890');

var_export($algorithm->verify('755224', 0));
echo PHP_EOL;
var_export($algorithm->verify('000000', 0));
```

Код выведет:

```text
array (
  0 => true,
  1 => 1,
)
array (
  0 => false,
  1 => NULL,
)
```

## Смотрите также

- [OtpAlgorithm::getSyncParameters](get-sync-parameters.md)
- [OtpAlgorithm::generateOTP](generate-otp.md)
