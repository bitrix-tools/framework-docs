---
title: Создать объект для сборки строки индекса MapBuilder::create
description: Метод MapBuilder::create создает пустой объект MapBuilder, чтобы вызвать методы добавления значений цепочкой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `MapBuilder::create` создает пустой объект для сборки строки поискового индекса. С него начинают цепочку вызовов `add*` и `build`.

Сигнатура метода в классе `Bitrix\Main\Search\MapBuilder`:

```php
public static function create()
```

## Возвращаемое значение

Метод возвращает новый объект класса, у которого его вызвали. Для наследника `MapBuilder` метод возвращает объект наследника.

## Примеры

**Пример.** Код создает объект, добавляет текст и получает строку индекса:

```php
<?php
use Bitrix\Main\Search\MapBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo MapBuilder::create()->addText('Kilo gram')->build();
```

Код выведет `Xvyb tenz`.

## Смотрите также

- [MapBuilder::build](build.md)
- [MapBuilder::addText](add-text.md)
