---
title: Подставить значения в шаблон NumberGenerator::parseTemplate
description: Абстрактный метод NumberGenerator::parseTemplate заменяет служебные слова генератора в шаблоне номера значениями.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NumberGenerator::parseTemplate` заменяет служебные слова генератора в шаблоне значениями и возвращает шаблон. Нумератор вызывает метод каждого генератора по очереди в [Numerator::getNext](../../numerator/get-next.md). Слова других генераторов метод оставляет без изменений.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\NumberGenerator`:

```php
public abstract function parseTemplate($template);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| template\* | `string` | Задает шаблон номера. В шаблоне могут быть слова, которые уже заменили другие генераторы |

## Возвращаемое значение

Метод возвращает строку — шаблон, в котором слова генератора заменены значениями.

## Особенности

Метод объявлен абстрактным, каждый генератор реализует его сам. Реализация `SequentNumberGenerator` увеличивает счетчик в базе данных.

## Примеры

**Пример.** Код заменяет слово `{PREFIX}` генератором `PrefixNumberGenerator`. Слово `{NUMBER}` генератор оставляет без изменений:

```php
<?php
use Bitrix\Main\Numerator\Generator\PrefixNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$generator = new PrefixNumberGenerator();
$generator->setConfig(['prefix' => 'DOC']);

echo $generator->parseTemplate('{PREFIX}-{NUMBER}');
```

Код выведет `DOC-{NUMBER}`.

## Смотрите также

- [NumberGenerator::parseTemplateForPreview](parse-template-for-preview.md)
- [NumberGenerator::getTemplateWordsForParse](get-template-words-for-parse.md)
