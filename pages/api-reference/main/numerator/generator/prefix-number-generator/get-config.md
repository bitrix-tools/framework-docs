---
title: Получить настройки генератора PrefixNumberGenerator::getConfig
description: Метод PrefixNumberGenerator::getConfig возвращает массив с префиксом, который нумератор сохраняет в базу данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PrefixNumberGenerator::getConfig` возвращает настройки генератора. Нумератор сохраняет их в базу данных методом [Numerator::save](../../numerator/save.md) и при загрузке передает обратно в [setConfig](set-config.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\PrefixNumberGenerator`:

```php
public function getConfig()
```

## Возвращаемое значение

Метод возвращает массив с одним ключом `prefix`. Значение — в разделе [Настройки генератора](index.md#settings). Если `setConfig` еще не вызывали, значение `prefix` — `null`.

## Примеры

**Пример.** Код передает генератору массив с лишним ключом и выводит настройки:

```php
<?php
use Bitrix\Main\Numerator\Generator\PrefixNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$generator = new PrefixNumberGenerator();
$generator->setConfig(['prefix' => 'DOC', 'length' => 5]);

print_r($generator->getConfig());
```

Генератор оставляет только `prefix`. Код выведет:

```text
Array
(
    [prefix] => DOC
)
```

## Смотрите также

- [PrefixNumberGenerator::setConfig](set-config.md)
- [Numerator::getConfig](../../numerator/get-config.md)
