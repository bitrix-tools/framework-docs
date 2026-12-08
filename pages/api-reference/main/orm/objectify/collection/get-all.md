---
title: Получить все объекты Collection::getAll
description: Метод Collection::getAll возвращает объекты коллекции массивом с числовыми ключами.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::getAll` возвращает объекты коллекции обычным массивом. Массив нужен, когда объекты передают в функцию PHP или берут по номеру, потому что коллекция не поддерживает доступ по индексу `$collection[0]`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function getAll()
```

## Возвращаемое значение

Метод возвращает массив объектов [EntityObject](../entity-object/index.md) с ключами `0`, `1`, `2` и далее в порядке коллекции. Если коллекция пуста, массив пустой.

## Примеры

**Пример.** Код получает массив объектов коллекции языков, выводит их число и код первого языка:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);
$list = $languages->getAll();

echo count($list) . ' ' . $list[0]->getLid();
```

Код выведет `2 en`.

## Смотрите также

- [Collection::getByPrimary](get-by-primary.md)
- [Collection::offsetGet](offset-get.md)
