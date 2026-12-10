---
title: Записать префикс PrefixNumberGenerator::setConfig
description: Метод PrefixNumberGenerator::setConfig записывает префикс из конфигурации нумератора и задает пустой префикс, если его нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PrefixNumberGenerator::setConfig` записывает префикс из настроек генератора. Нумератор вызывает метод в [Numerator::setConfig](../../numerator/set-config.md) и передает в него массив под ключом `PrefixNumberGenerator::getType()`.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\PrefixNumberGenerator`:

```php
public function setConfig($config)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `array\|null` | Задает настройки генератора. Состав — в разделе [Настройки генератора](index.md#settings). Значение `null` задает пустой префикс |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если ключа `prefix` нет в массиве, метод задает пустой префикс.
- Метод не приводит `prefix` к строке. Если передать число, [getConfig](get-config.md) вернет число.

## Примеры

**Пример.** Код задает генератору префикс и подставляет его в шаблон:

```php
<?php
use Bitrix\Main\Numerator\Generator\PrefixNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$generator = new PrefixNumberGenerator();
$generator->setConfig(['prefix' => 'ACT']);

echo $generator->parseTemplate('{PREFIX}-{NUMBER}');
```

Код выведет `ACT-{NUMBER}`.

## Смотрите также

- [PrefixNumberGenerator::getConfig](get-config.md)
- [Numerator::setConfig](../../numerator/set-config.md)
