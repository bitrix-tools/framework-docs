---
title: Изменить нумератор Numerator::update
description: Статический метод Numerator::update заменяет сохраненную конфигурацию нумератора переданной и сохраняет счетчики, если в шаблоне есть {NUMBER}.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::update` заменяет сохраненную конфигурацию нумератора переданной. Передайте конфигурацию целиком в формате [setConfig](set-config.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public static function update($numId, $config)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numId\* | `int` | Задает идентификатор нумератора |
| config\* | `array` | Задает полную конфигурацию нумератора в формате метода [setConfig](set-config.md) |

## Возвращаемое значение

- `Bitrix\Main\ORM\Data\UpdateResult` — при успехе. Если нумератора с таким идентификатором нет, результат содержит ошибку `Нумератор с таким ID не найден`.
- `Bitrix\Main\Result` с ошибкой — если конфигурация не прошла проверку, например не заполнены `name` или `template`.

## Особенности

- Параметры, которых нет в конфигурации, получают значения по умолчанию. Без `type` нумератор получит тип `DEFAULT`, без `code` потеряет символьный код. Поэтому возьмите текущую конфигурацию методом [getConfig](get-config.md) и измените нужные значения.
- Если в новом шаблоне есть `{NUMBER}`, метод оставляет счетчики нумератора. Если `{NUMBER}` в шаблоне нет, метод удаляет счетчики.

## Примеры

**Пример.** Код меняет шаблон нумератора с кодом `vendor_module_doc` и выдает номер по новому шаблону. Нумератор создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    $config = $numerator->getConfig();
    $config[Numerator::getType()]['template'] = 'D-{NUMBER}';

    $result = Numerator::update($numerator->getId(), $config);
    $updated = $result->isSuccess() ? Numerator::loadByCode('vendor_module_doc') : null;
    if ($updated !== null)
    {
        echo $updated->getNext();
    }
    else
    {
        echo implode(', ', $result->getErrorMessages());
    }
}
```

Для нового нумератора код выведет `D-00001`. Счетчик сохранился, длина номера осталась пять знаков.

## Смотрите также

- [Numerator::getConfig](get-config.md)
- [Numerator::save](save.md)
- [Изменить настройки нумератора](../../../../advanced/numerator.md#update)
