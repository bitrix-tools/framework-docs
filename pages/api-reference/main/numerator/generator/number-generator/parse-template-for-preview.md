---
title: Подставить значения для предпросмотра NumberGenerator::parseTemplateForPreview
description: Метод NumberGenerator::parseTemplateForPreview заменяет служебные слова генератора для предпросмотра номера и не меняет сохраненные данные.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NumberGenerator::parseTemplateForPreview` заменяет служебные слова генератора для предпросмотра номера. Нумератор вызывает метод в [Numerator::previewNextNumber](../../numerator/preview-next-number.md). Реализация в генераторе не должна менять счетчики и другие сохраненные данные.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\NumberGenerator`:

```php
public function parseTemplateForPreview($template)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| template\* | `string` | Задает шаблон номера |

## Возвращаемое значение

Метод возвращает строку — шаблон с подставленными значениями.

## Особенности

В базовом классе метод вызывает [parseTemplate](parse-template.md). Если `parseTemplate` генератора меняет сохраненные данные, переопределите и этот метод. Так сделано в `SequentNumberGenerator`. Его метод читает счетчик, но не увеличивает его.

## Примеры

**Пример.** Код получает предпросмотр шаблона генератором `PrefixNumberGenerator`. Генератор не переопределяет метод, поэтому результат совпадает с `parseTemplate`:

```php
<?php
use Bitrix\Main\Numerator\Generator\PrefixNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$generator = new PrefixNumberGenerator();
$generator->setConfig(['prefix' => 'DOC']);

echo $generator->parseTemplateForPreview('{PREFIX}-{NUMBER}');
```

Код выведет `DOC-{NUMBER}`.

## Смотрите также

- [NumberGenerator::parseTemplate](parse-template.md)
- [Numerator::previewNextNumber](../../numerator/preview-next-number.md)
