---
title: Проверить конфигурацию PrefixNumberGenerator::validateConfig
description: Метод PrefixNumberGenerator::validateConfig проверяет конфигурацию нумератора и всегда возвращает успешный результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PrefixNumberGenerator::validateConfig` проверяет конфигурацию нумератора перед записью настроек. Нумератор вызывает метод в [Numerator::setConfig](../../numerator/set-config.md) и при загрузке нумератора. Ошибки из результата возвращает `setConfig`.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\PrefixNumberGenerator`:

```php
public function validateConfig($config)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `array` | Задает конфигурацию нумератора целиком, со всеми ключами |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Result` без ошибок. Генератор `PrefixNumberGenerator` не проверяет настройки, поэтому пустой префикс тоже допустим.

## Примеры

**Пример.** Код проверяет конфигурацию с пустым префиксом. Генератор не проверяет настройки, поэтому результат успешный:

```php
<?php
use Bitrix\Main\Numerator\Generator\PrefixNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$generator = new PrefixNumberGenerator();
$result = $generator->validateConfig([
    PrefixNumberGenerator::getType() => ['prefix' => ''],
]);

var_dump($result->isSuccess());
```

Код выведет `bool(true)`.

## Смотрите также

- [PrefixNumberGenerator::setConfig](set-config.md)
- [Numerator::setConfig](../../numerator/set-config.md)
