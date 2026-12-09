---
title: Проверить конфигурацию SequentNumberGenerator::validateConfig
description: Метод SequentNumberGenerator::validateConfig проверяет конфигурацию нумератора и всегда возвращает успешный результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SequentNumberGenerator::validateConfig` проверяет конфигурацию нумератора перед записью настроек. Нумератор вызывает метод в [Numerator::setConfig](../../numerator/set-config.md) и при загрузке нумератора. Ошибки из результата возвращает `setConfig`.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\SequentNumberGenerator`:

```php
public function validateConfig($config)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `array` | Задает конфигурацию нумератора целиком, со всеми ключами |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Result` без ошибок. Генератор `SequentNumberGenerator` не проверяет настройки.

## Примеры

**Пример.** Код проверяет конфигурацию с отрицательным шагом. Генератор не проверяет настройки, поэтому результат успешный:

```php
<?php
use Bitrix\Main\Numerator\Generator\SequentNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$generator = new SequentNumberGenerator();
$result = $generator->validateConfig([
    SequentNumberGenerator::getType() => ['step' => -1],
]);

var_dump($result->isSuccess());
```

Код выведет `bool(true)`.

## Смотрите также

- [SequentNumberGenerator::setConfig](set-config.md)
- [Numerator::setConfig](../../numerator/set-config.md)
