---
title: Получить конфигурацию нумератора NumeratorTable::loadSettings
description: Статический метод NumeratorTable::loadSettings возвращает конфигурацию нумератора из базы данных в формате метода Numerator::setConfig.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NumeratorTable::loadSettings` читает запись нумератора и возвращает конфигурацию в формате метода [Numerator::setConfig](../../numerator/set-config.md). Метод [Numerator::load](../../numerator/load.md) загружает нумератор по этой конфигурации.

Сигнатура метода в классе `Bitrix\Main\Numerator\Model\NumeratorTable`:

```php
public static function loadSettings($numeratorId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numeratorId\* | `int` | Задает идентификатор нумератора |

## Возвращаемое значение

Метод возвращает массив конфигурации. Если нумератора нет, метод возвращает `false`.

#|
|| Ключ | Значение ||
|| `Numerator::getType()` | Массив с ключами:

- `idFromDb` — идентификатор нумератора,
- `name` — название,
- `template` — шаблон,
- `type` — тип,
- `code` — символьный код ||
|| Тип генератора, например `SequentNumberGenerator::getType()` | Настройки генератора из поля `SETTINGS`. Настройки генератора [SequentNumberGenerator](../../generator/sequent-number-generator/index.md) дополнительно содержат ключ `numeratorId` с идентификатором нумератора ||
|#

## Примеры

**Пример.** Код выводит шаблон и шаг счетчика нумератора с кодом `vendor_module_doc`. Нумератор создан в примере на странице [Numerator](../../numerator/index.md):

```php
<?php
use Bitrix\Main\Numerator\Generator\SequentNumberGenerator;
use Bitrix\Main\Numerator\Model\NumeratorTable;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = NumeratorTable::loadSettings(NumeratorTable::getIdByCode('vendor_module_doc'));
if ($config !== false)
{
    echo $config[Numerator::getType()]['template'] . PHP_EOL;
    echo $config[SequentNumberGenerator::getType()]['step'] . PHP_EOL;
}
```

Код выведет `DOC-{NUMBER}` и `1`.

## Смотрите также

- [Numerator::load](../../numerator/load.md)
- [Numerator::getConfig](../../numerator/get-config.md)
