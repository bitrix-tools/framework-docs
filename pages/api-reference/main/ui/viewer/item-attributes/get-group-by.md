---
title: Получить идентификатор группы ItemAttributes::getGroupBy
description: Метод ItemAttributes::getGroupBy возвращает идентификатор группы, в которой просмотрщик листает файл, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::getGroupBy` возвращает идентификатор группы файла из атрибута `data-viewer-group-by`. По этому идентификатору код может добавить в ту же группу еще один файл.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function getGroupBy()
```

## Возвращаемое значение

Метод возвращает значение атрибута или `null`, если группу не задали.

## Особенности

Метод [setGroupBy](set-group-by.md) хранит значение уже экранированным. Для группы `a&b` метод `getGroupBy` вернет `a&amp;b`. Если передать такую строку в `setGroupBy` еще раз, она изменится, и файлы окажутся в разных группах. Не используйте в идентификаторе символы `&`, `"`, `<` и `>`.

## Примеры

**Пример.** Код добавляет второй файл в группу первого:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$contract = ItemAttributes::buildAsUnknownType('/files/15/')->setGroupBy('deal-42');
$invoice = ItemAttributes::buildAsUnknownType('/files/16/');

var_dump($invoice->getGroupBy());

$invoice->setGroupBy($contract->getGroupBy());
var_dump($invoice->getGroupBy());
```

Код выведет `NULL` и `string(7) "deal-42"`.

## Смотрите также

- [ItemAttributes::setGroupBy](set-group-by.md)
- [ItemAttributes::unsetGroupBy](unset-group-by.md)
