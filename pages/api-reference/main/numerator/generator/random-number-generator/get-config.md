---
title: Получить настройки генератора RandomNumberGenerator::getConfig
description: Метод RandomNumberGenerator::getConfig возвращает массив с длиной случайной строки, который нумератор сохраняет в базу данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RandomNumberGenerator::getConfig` возвращает настройки генератора. Нумератор сохраняет их в базу данных методом [Numerator::save](../../numerator/save.md) и при загрузке передает обратно в [setConfig](set-config.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\RandomNumberGenerator`:

```php
public function getConfig()
```

## Возвращаемое значение

Метод возвращает массив с одним ключом `length`. Значение — в разделе [Настройки генератора](index.md#settings). Если `setConfig` еще не вызывали, значение `length` — `null`.

## Примеры

**Пример.** Код передает генератору `null` и выводит настройки по умолчанию:

```php
<?php
use Bitrix\Main\Numerator\Generator\RandomNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$generator = new RandomNumberGenerator();
$generator->setConfig(null);

print_r($generator->getConfig());
```

Код выведет:

```text
Array
(
    [length] => 5
)
```

## Смотрите также

- [RandomNumberGenerator::setConfig](set-config.md)
- [Numerator::getConfig](../../numerator/get-config.md)
