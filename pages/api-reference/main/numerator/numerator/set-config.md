---
title: Передать конфигурацию нумератору Numerator::setConfig
description: Метод Numerator::setConfig проверяет конфигурацию, создает генераторы по словам шаблона и передает им настройки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::setConfig` проверяет конфигурацию и передает ее нумератору. По служебным словам шаблона метод создает генераторы и передает каждому его настройки.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public function setConfig($config)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `array` | Задает конфигурацию. Ключ — значение метода `getType()` класса нумератора или генератора, значение — массив его параметров. Состав параметров описан в разделе [Передать конфигурацию](../../../../advanced/numerator.md#config) статьи «Нумератор» |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Result`. Результат содержит ошибку, если:

- в конфигурации нет ключа [Numerator::getType()](get-type.md),
- не заполнены параметры `name` или `template`,
- параметр `code` передан, но это не строка, пустая строка или код другого нумератора,
- метод `validateConfig` генератора вернул ошибку.

## Особенности

- Генератор получает настройки, только если его служебное слово есть в шаблоне. Слова генераторов, недоступных типу нумератора, остаются в номере без замены.
- Параметры генератора, которых нет в конфигурации, получают значения по умолчанию.
- Значение `null` в параметре `code` означает нумератор без кода.

## Примеры

**Пример.** Код передает конфигурацию без названия и выводит ошибку проверки:

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::create();
$result = $numerator->setConfig([
    Numerator::getType() => [
        'template' => 'DOC-{NUMBER}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
]);

if (!$result->isSuccess())
{
    echo implode(', ', $result->getErrorMessages());
}
```

Код выведет `Не заполнено обязательное поле: название нумератора`.

## Смотрите также

- [Numerator::create](create.md)
- [Numerator::save](save.md)
- [Numerator::getConfig](get-config.md)
- [Передать конфигурацию](../../../../advanced/numerator.md#config)
