---
title: Записать длину строки RandomNumberGenerator::setConfig
description: Метод RandomNumberGenerator::setConfig записывает длину случайной строки из конфигурации нумератора и задает длину 5, если ее нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RandomNumberGenerator::setConfig` записывает длину случайной строки из настроек генератора. Нумератор вызывает метод в [Numerator::setConfig](../../numerator/set-config.md) и передает в него массив под ключом `RandomNumberGenerator::getType()`.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\RandomNumberGenerator`:

```php
public function setConfig($config)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `array\|null` | Задает настройки генератора. Состав — в разделе [Настройки генератора](index.md#settings). Значение `null` задает длину `5` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод приводит `length` к целому числу.
- Если ключа `length` нет в массиве, метод задает длину `5`.

## Примеры

**Пример.** Код передает длину строкой `'8'`, затем выводит настройку `length` и длину подставленной строки:

```php
<?php
use Bitrix\Main\Numerator\Generator\RandomNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$generator = new RandomNumberGenerator();
$generator->setConfig(['length' => '8']);

var_dump($generator->getConfig()['length']);
var_dump(strlen($generator->parseTemplate('{RANDOM}')));
```

Код выведет `int(8)` дважды.

## Смотрите также

- [RandomNumberGenerator::getConfig](get-config.md)
- [Numerator::setConfig](../../numerator/set-config.md)
