---
title: Получить ключ настроек нумератора Numerator::getType
description: Статический метод Numerator::getType возвращает строку, под которой параметры нумератора лежат в массиве конфигурации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::getType` возвращает ключ, под которым параметры нумератора лежат в массиве конфигурации [setConfig](set-config.md) и [getConfig](get-config.md). Метод не связан с типом нумератора из параметра `type`.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public static function getType()
```

## Возвращаемое значение

Метод возвращает полное имя класса, в котором обратные слеши заменены подчеркиваниями. Для класса `Numerator` — `Bitrix_Main_Numerator_Numerator`.

## Примеры

**Пример.** Код выводит ключ настроек нумератора:

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Numerator::getType();
```

Код выведет `Bitrix_Main_Numerator_Numerator`.

## Смотрите также

- [Numerator::setConfig](set-config.md)
- [NumberGenerator::getType](../generator/number-generator/get-type.md)
