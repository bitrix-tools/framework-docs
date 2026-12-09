---
title: Создать фрагмент документа Document::createDocumentFragment
description: Метод Document::createDocumentFragment не реализован и всегда выбрасывает исключение DomException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::createDocumentFragment` объявлен по аналогии с интерфейсом DOM, но не реализован. Любой вызов выбрасывает исключение.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function createDocumentFragment()
```

## Возвращаемое значение

Метод не возвращает значение, он всегда выбрасывает исключение.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Web\DOM\DomException` | Всегда, с сообщением `Not implemented` |

## Особенности

- Чтобы добавить несколько узлов разом, создайте элемент-контейнер методом [createElement](create-element.md) или разберите фрагмент разметки методом [loadHTML](load-html.md).

## Примеры

**Пример.** Код показывает исключение:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\DomException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();

try
{
    $document->createDocumentFragment();
}
catch (DomException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет `Not implemented`.

## Смотрите также

- [Document::createElement](create-element.md)
