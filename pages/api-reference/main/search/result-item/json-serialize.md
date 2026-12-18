---
title: Получить данные элемента для JSON ResultItem::jsonSerialize
description: Метод ResultItem::jsonSerialize возвращает данные элемента результата поиска массивом, который json_encode и контроллер превращают в JSON.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::jsonSerialize` возвращает данные элемента массивом. PHP вызывает метод сам, когда объект передают в `json_encode`. В таком виде элемент попадает в ответ действия [SearchAction](../search-action/index.md).

Те же ключи доступны, когда код читает объект как массив, например `$item['title']`.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function jsonSerialize(): array
```

## Возвращаемое значение

Метод возвращает массив с ключами:

- `id` — идентификатор из [getId](get-id.md),
- `type` — тип из [getType](get-type.md),
- `title` — название из [getTitle](get-title.md),
- `module` — модуль из [getModule](get-module.md),
- `subTitle` — подзаголовок из [getSubTitle](get-sub-title.md),
- `actions` — пустой массив из [getActions](get-actions.md),
- `links` — ссылки из [getLinks](get-links.md), значения — объекты `Uri`,
- `attributes` — атрибуты из [getAttributes](get-attributes.md).

Отдельного ключа для ссылки на просмотр нет. Ссылка входит в `links` под именем `show`.

## Примеры

**Пример.** Код получает данные элемента массивом и выводит ключи:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Kilogram', '/units/kg/', 'kg');

echo implode(', ', array_keys($item->jsonSerialize()));
```

Код выведет `id, type, title, module, subTitle, actions, links, attributes`.

## Смотрите также

- [ResultItem::offsetGet](offset-get.md)
- [SearchAction::run](../search-action/run.md)
