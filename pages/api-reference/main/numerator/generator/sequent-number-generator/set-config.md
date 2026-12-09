---
title: Записать настройки генератора SequentNumberGenerator::setConfig
description: Метод SequentNumberGenerator::setConfig записывает настройки генератора из конфигурации нумератора и подставляет значения по умолчанию для незаданных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SequentNumberGenerator::setConfig` записывает настройки генератора. Нумератор вызывает метод в [Numerator::setConfig](../../numerator/set-config.md) и передает в него массив под ключом `SequentNumberGenerator::getType()`.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\SequentNumberGenerator`:

```php
public function setConfig($config)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `array\|null` | Задает настройки генератора. Состав параметров — в разделе [Настройки генератора](index.md#settings). Значение `null` задает все параметры по умолчанию |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод приводит `start`, `step` и `length` к целому числу, `padString` — к строке, `isDirectNumeration` — к логическому значению.
- Параметры, которых нет в массиве, получают значения по умолчанию.

## Примеры

**Пример.** Код задает генератору начало и длину номера и выводит настройки:

```php
<?php
use Bitrix\Main\Numerator\Generator\SequentNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$generator = new SequentNumberGenerator();
$generator->setConfig(['start' => '100', 'length' => 5]);

$config = $generator->getConfig();
var_dump($config['start'], $config['step'], $config['length']);
```

Код выведет `int(100)`, `int(1)` и `int(5)`.

## Смотрите также

- [SequentNumberGenerator::getConfig](get-config.md)
- [SequentNumberGenerator::validateConfig](validate-config.md)
- [Numerator::setConfig](../../numerator/set-config.md)
