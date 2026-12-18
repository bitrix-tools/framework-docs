---
title: Получить строку для поискового индекса MapBuilder::build
description: Метод MapBuilder::build возвращает добавленные значения одной строкой через пробел и отбрасывает значения короче минимальной длины слова.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `MapBuilder::build` возвращает строку для колонки с полнотекстовым индексом. Строка содержит добавленные значения через пробел в порядке добавления.

Сигнатура метода в классе `Bitrix\Main\Search\MapBuilder`:

```php
public function build()
```

## Возвращаемое значение

Метод возвращает строку. Если подходящих значений нет, метод возвращает пустую строку.

## Особенности

- Метод отбрасывает значения короче минимальной длины слова. Длину возвращает метод [Helper::getMinTokenSize](../../orm/query/filter/helper/get-min-token-size.md), по умолчанию — `3`.
- Метод не очищает добавленные значения. Повторный вызов возвращает ту же строку, а значения, добавленные после вызова, попадут в следующую строку вместе с прежними.

## Примеры

**Пример.** Код получает строку индекса, добавляет еще одно значение и получает строку снова:

```php
<?php
use Bitrix\Main\Search\MapBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$builder = MapBuilder::create()
    ->addInteger(7)
    ->addText('kg')
;

var_dump($builder->build());

$builder->addText('Kilo gram');

var_dump($builder->build());
```

На сайте, где минимальная длина слова — `3`, код выведет:

```text
string(3) "007"
string(13) "007 Xvyb tenz"
```

Значение `kg` короче трех символов, поэтому его нет ни в одной строке.

## Смотрите также

- [MapBuilder::create](create.md)
- [Helper::getMinTokenSize](../../orm/query/filter/helper/get-min-token-size.md)
- [Content](../content/index.md)
