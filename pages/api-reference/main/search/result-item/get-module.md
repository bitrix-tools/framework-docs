---
title: Получить модуль элемента ResultItem::getModule
description: Метод ResultItem::getModule возвращает идентификатор модуля, который нашел элемент результата поиска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::getModule` возвращает идентификатор модуля элемента, который задал метод [setModule](set-module.md) или метод [SearchAction::run](../search-action/run.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function getModule()
```

## Возвращаемое значение

Метод возвращает идентификатор модуля, например `vendor.example`. Если модуль не задан, метод возвращает `null`.

## Примеры

**Пример.** Код задает модуль элемента и выводит его:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Kilogram', '/units/kg/'))->setModule('vendor.example');

echo $item->getModule();
```

Код выведет `vendor.example`.

## Смотрите также

- [ResultItem::setModule](set-module.md)
