---
title: Получить параметры синхронизации OtpAlgorithm::getSyncParameters
description: Абстрактный метод OtpAlgorithm::getSyncParameters подбирает параметры синхронизации устройства по двум кодам пользователя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OtpAlgorithm::getSyncParameters` подбирает параметры, по которым сервер и устройство пользователя снова считают одинаковые коды. Метод абстрактный: каждый алгоритм синхронизирует устройство по-своему.

Сигнатура метода в классе `Bitrix\Main\Security\Mfa\OtpAlgorithm`:

```php
abstract public function getSyncParameters($inputA, $inputB);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| inputA\* | `string` | Задает первый код, который ввел пользователь |
| inputB\* | `string` | Задает второй код. Нужен, если алгоритм требует два кода, — это сообщает [isTwoCodeRequired](is-two-code-required.md) |

## Возвращаемое значение

Метод возвращает строку с параметрами синхронизации. Формат задает реализация, а принимает результат метод [verify](verify.md) в параметре `params`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Security\OtpException` | Пару кодов не удалось сопоставить с секретным ключом в пределах окна синхронизации. Реализации бросают исключение с сообщением `Cannot synchronize this secret key with the provided password values.` |

## Реализации {#implementations}

**`HotpAlgorithm`.** Перебирает счетчики в пределах окна синхронизации `SYNC_WINDOW` — 15000 значений. Первый код должен подойти к счетчику, второй — к следующему за ним. Возвращает номер счетчика строкой.

**`TotpAlgorithm`.** Сначала проверяет первый код в текущем интервале, затем ищет смещение часов в пределах `SYNC_WINDOW` — 180 интервалов. Второй код метод не использует. Возвращает смещение и счетчик в виде `<смещение>:0`.

## Особенности

- Синхронизация меняет состояние объекта: `HotpAlgorithm` и `TotpAlgorithm` сужают окно проверки на время подбора.
- `HotpAlgorithm` не возвращает окно проверки к прежнему значению: после синхронизации тот же объект проверяет только один счетчик. Следующий код проверяйте новым объектом алгоритма.
- Результат нужно сохранить как параметры пользователя: без него следующая проверка кода начнется с прежних параметров.

## Примеры

**Пример.** Код синхронизирует устройство `HotpAlgorithm` по двум кодам и проверяет следующий код с полученными параметрами:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HotpAlgorithm();
$algorithm->setSecret('12345678901234567890');

$first = $algorithm->generateOTP(0);
$second = $algorithm->generateOTP(1);
$params = $algorithm->getSyncParameters($first, $second);

echo $params . PHP_EOL;

$checker = new HotpAlgorithm();
$checker->setSecret('12345678901234567890');
var_export($checker->verify($checker->generateOTP((int)$params + 1), $params));
```

Код выведет:

```text
1
array (
  0 => true,
  1 => 3,
)
```

## Смотрите также

- [OtpAlgorithm::verify](verify.md)
- [OtpAlgorithm::isTwoCodeRequired](is-two-code-required.md)
