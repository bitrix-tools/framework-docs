---
title: ResultItem — элемент результата поиска
description: Класс Bitrix\Main\Search\ResultItem описывает найденный элемент — название, ссылку, идентификатор, тип, модуль и атрибуты — и преобразуется в JSON для ответа действия SearchAction.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Search`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ResultItem` описывает один найденный элемент в ответе действия [SearchAction](../search-action/index.md). Метод `provideData` наследника создает объекты `ResultItem` и возвращает их списком.

Объект хранит данные элемента:

- название и ссылку на просмотр — их передают в конструктор,
- идентификатор, тип, подзаголовок и модуль,
- именованные ссылки, например на скачивание,
- атрибуты — произвольные данные элемента.

Контроллер преобразует объект в JSON методом [jsonSerialize](json-serialize.md). Значения объекта можно читать как элементы массива, например `$item['title']`. Записывать значения так нельзя.

Класс объявлен как `final`, наследовать его нельзя. Методы `set*`, `addLink` и `unsetAttribute` возвращают тот же объект, поэтому их можно вызывать цепочкой.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает элемент с названием и ссылкой на просмотр | |
| [getId](get-id.md) | Возвращает идентификатор элемента | |
| [setId](set-id.md) | Задает идентификатор элемента | |
| [getType](get-type.md) | Возвращает тип элемента | |
| [setType](set-type.md) | Задает тип элемента | |
| [getTitle](get-title.md) | Возвращает название элемента | |
| [setTitle](set-title.md) | Задает название элемента | |
| [getShowLink](get-show-link.md) | Возвращает ссылку на просмотр элемента | |
| [setShowLink](set-show-link.md) | Задает ссылку на просмотр элемента | |
| [getModule](get-module.md) | Возвращает модуль элемента | |
| [setModule](set-module.md) | Задает модуль элемента | |
| [getSubTitle](get-sub-title.md) | Возвращает подзаголовок элемента | |
| [setSubTitle](set-sub-title.md) | Задает подзаголовок элемента | |
| [getActions](get-actions.md) | Возвращает пустой список действий | |
| [getLinks](get-links.md) | Возвращает ссылки элемента | |
| [setLinks](set-links.md) | Заменяет все ссылки элемента | |
| [addLink](add-link.md) | Добавляет или заменяет ссылку по имени | |
| [getAttributes](get-attributes.md) | Возвращает атрибуты элемента | |
| [setAttributes](set-attributes.md) | Заменяет все атрибуты элемента | |
| [setAttribute](set-attribute.md) | Задает значение атрибута по имени | |
| [unsetAttribute](unset-attribute.md) | Удаляет атрибут по имени | |
| [jsonSerialize](json-serialize.md) | Возвращает данные элемента массивом для JSON | |
| [offsetExists](offset-exists.md) | Проверяет, есть ли у элемента ключ данных | |
| [offsetGet](offset-get.md) | Возвращает значение по ключу данных | |
| [offsetSet](offset-set.md) | Выбрасывает исключение при записи как в массив | |
| [offsetUnset](offset-unset.md) | Выбрасывает исключение при удалении как из массива | |

## Наследование

Класс реализует интерфейсы PHP `JsonSerializable` и `ArrayAccess`.

## Примеры

**Пример.** Код создает элемент с типом, подзаголовком и ссылкой на скачивание и выводит его в JSON:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Invoice 15', '/docs/invoice/15/', 15))
    ->setType('invoice')
    ->setSubTitle('Status: draft')
    ->addLink('download', '/docs/invoice/15/download/')
;

echo json_encode($item, JSON_UNESCAPED_SLASHES);
```

Код выведет:

```text
{"id":15,"type":"invoice","title":"Invoice 15","module":null,"subTitle":"Status: draft","actions":[],"links":{"show":"/docs/invoice/15/","download":"/docs/invoice/15/download/"},"attributes":[]}
```

## Смотрите также

- [SearchAction](../search-action/index.md)
- [SearchAction::provideData](../search-action/provide-data.md)
