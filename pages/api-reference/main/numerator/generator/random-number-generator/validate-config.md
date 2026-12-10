---
title: Проверить конфигурацию RandomNumberGenerator::validateConfig
description: Метод RandomNumberGenerator::validateConfig проверяет конфигурацию нумератора и всегда возвращает успешный результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RandomNumberGenerator::validateConfig` проверяет конфигурацию нумератора перед записью настроек. Нумератор вызывает метод в [Numerator::setConfig](../../numerator/set-config.md) и при загрузке нумератора. Ошибки из результата возвращает `setConfig`.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\RandomNumberGenerator`:

```php
public function validateConfig($config)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `array` | Задает конфигурацию нумератора целиком, со всеми ключами |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Result` без ошибок. Генератор `RandomNumberGenerator` не проверяет длину строки. При `length` меньше `1` генератор подставляет вместо `{RANDOM}` пустую строку.

## Примеры

**Пример.** Код проверяет конфигурацию с отрицательной длиной и подставляет строку в шаблон:

```php
<?php
use Bitrix\Main\Numerator\Generator\RandomNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = [RandomNumberGenerator::getType() => ['length' => -5]];

$generator = new RandomNumberGenerator();
var_dump($generator->validateConfig($config)->isSuccess());

$generator->setConfig($config[RandomNumberGenerator::getType()]);
var_dump($generator->parseTemplate('{RANDOM}'));
```

Код выведет `bool(true)` и `string(0) ""`.

## Смотрите также

- [RandomNumberGenerator::setConfig](set-config.md)
- [Numerator::setConfig](../../numerator/set-config.md)
