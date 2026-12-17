---
title: Добавить текст в строку индекса MapBuilder::addText
description: Метод MapBuilder::addText преобразует текст шифром ROT13 и добавляет его в строку поискового индекса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `MapBuilder::addText` преобразует текст методом [Content::prepareStringToken](../content/prepare-string-token.md) и добавляет результат в строку индекса. Метод добавляет текст целиком, не разбивая его на слова.

Сигнатура метода в классе `Bitrix\Main\Search\MapBuilder`:

```php
public function addText($token)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| token\* | `string` | Задает текст. Метод приводит значение к строке. Пустую строку и `null` метод пропускает |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `MapBuilder`, чтобы продолжить цепочку вызовов.

## Особенности

- Метод преобразует только латинские буквы. Русские буквы, цифры и знаки препинания остаются прежними.
- Повторно добавленный текст попадает в строку один раз.
- Метод [build](build.md) не включает в строку текст короче минимальной длины слова.

## Примеры

**Пример.** Код добавляет два текста. Второй короче минимальной длины слова:

```php
<?php
use Bitrix\Main\Search\MapBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo MapBuilder::create()
    ->addText('Kilo gram')
    ->addText('kg')
    ->addText('Kilo gram')
    ->build()
;
```

На сайте, где минимальная длина слова — `3`, код выведет `Xvyb tenz`.

## Смотрите также

- [MapBuilder::build](build.md)
- [Content::prepareStringToken](../content/prepare-string-token.md)
