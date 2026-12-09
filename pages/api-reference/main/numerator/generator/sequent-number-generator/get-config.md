---
title: Получить настройки генератора SequentNumberGenerator::getConfig
description: Метод SequentNumberGenerator::getConfig возвращает настройки генератора, которые нумератор сохраняет в базу данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SequentNumberGenerator::getConfig` возвращает настройки генератора. Нумератор сохраняет их в базу данных методом [Numerator::save](../../numerator/save.md) и при загрузке передает обратно в [setConfig](set-config.md). Значения счетчика в настройки не входят.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\SequentNumberGenerator`:

```php
public function getConfig()
```

## Возвращаемое значение

Метод возвращает массив с ключами `start`, `step`, `length`, `padString`, `periodicBy`, `timezone` и `isDirectNumeration`. Значения ключей — в разделе [Настройки генератора](index.md#settings).

## Примеры

**Пример.** Код задает генератору шаг и выводит настройки:

```php
<?php
use Bitrix\Main\Numerator\Generator\SequentNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$generator = new SequentNumberGenerator();
$generator->setConfig(['step' => 10]);

print_r($generator->getConfig());
```

Код выведет:

```text
Array
(
    [start] => 1
    [step] => 10
    [length] => 0
    [padString] => 0
    [periodicBy] =>
    [timezone] =>
    [isDirectNumeration] =>
)
```

## Смотрите также

- [SequentNumberGenerator::setConfig](set-config.md)
- [Numerator::getConfig](../../numerator/get-config.md)
