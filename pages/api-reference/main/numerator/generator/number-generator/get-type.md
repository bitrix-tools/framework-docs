---
title: Получить ключ настроек генератора NumberGenerator::getType
description: Статический метод NumberGenerator::getType возвращает строку, под которой настройки генератора лежат в конфигурации нумератора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NumberGenerator::getType` возвращает ключ, под которым настройки генератора лежат в конфигурации нумератора. Этот ключ используют в [Numerator::setConfig](../../numerator/set-config.md), [Numerator::getConfig](../../numerator/get-config.md) и в результатах методов, которые группируют данные по генераторам.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\NumberGenerator`:

```php
public static function getType()
```

## Возвращаемое значение

Метод возвращает полное имя класса, через который его вызвали, с подчеркиваниями вместо обратных слешей.

## Примеры

**Пример.** Код передает нумератору настройки генератора `SequentNumberGenerator` под его ключом и выводит ключи конфигурации:

```php
<?php
use Bitrix\Main\Numerator\Generator\SequentNumberGenerator;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = [
    Numerator::getType() => [
        'name' => 'Нумератор документов',
        'template' => 'DOC-{NUMBER}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
    SequentNumberGenerator::getType() => [
        'start' => 100,
    ],
];

$numerator = Numerator::create();
$numerator->setConfig($config);

echo implode(PHP_EOL, array_keys($numerator->getConfig()));
```

Код выведет два ключа: `Bitrix_Main_Numerator_Numerator` и `Bitrix_Main_Numerator_Generator_SequentNumberGenerator`.

## Смотрите также

- [Numerator::getType](../../numerator/get-type.md)
- [Numerator::setConfig](../../numerator/set-config.md)
