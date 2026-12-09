---
title: Получить конфигурацию нумератора Numerator::getConfig
description: Метод Numerator::getConfig возвращает текущую конфигурацию нумератора и его генераторов со значениями всех параметров.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::getConfig` возвращает текущую конфигурацию нумератора и генераторов с настройками. Формат совпадает с форматом [setConfig](set-config.md), поэтому результат передают в [update](update.md) после изменения нужных значений.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public function getConfig()
```

## Возвращаемое значение

Метод возвращает массив. Ключ — значение метода `getType()` класса нумератора или генератора.

#|
|| Ключ | Описание ||
|| `Numerator::getType()`<br>`array` | Параметры нумератора `name`, `template`, `id`, `code` и `type` ||
|| `SequentNumberGenerator::getType()` и ключи других генераторов<br>`array` | Параметры генератора со значениями по умолчанию для незаданных. Ключ есть, только если служебное слово генератора есть в шаблоне, генератор доступен типу нумератора и у генератора есть настройки ||
|#

## Особенности

После [load](load.md) параметр `id` — строка, после [save](save.md) нового нумератора — число.

## Примеры

**Пример.** Код меняет название нумератора с кодом `vendor_module_doc` и сохраняет конфигурацию. Нумератор создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    $config = $numerator->getConfig();
    $config[Numerator::getType()]['name'] = 'Нумератор накладных';

    $result = Numerator::update($numerator->getId(), $config);
    echo $result->isSuccess() ? 'OK' : implode(', ', $result->getErrorMessages());
}
```

Код выведет `OK`.

## Смотрите также

- [Numerator::setConfig](set-config.md)
- [Numerator::update](update.md)
