---
title: Создать комментарий Document::createComment
description: Метод Document::createComment создает узел HTML-комментария, владельцем которого будет документ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::createComment` создает узел комментария. В разметке он выводится как `<!--текст-->`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function createComment($comment)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| comment\* | `string` | Задает текст комментария без `<!--` и `-->` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Web\DOM\Comment`.

## Особенности

- Текст комментария [saveHTML](save-html.md) выводит без экранирования. Не передавайте в комментарий данные пользователя. Последовательность `-->` в них закроет комментарий.

## Примеры

**Пример.** Код добавляет комментарий в документ:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<p>Текст</p>');
$document->appendChild($document->createComment(' сгенерировано '));

echo $document->saveHTML();
```

Код выведет `<p>Текст</p><!-- сгенерировано -->`.

## Смотрите также

- [Document::createTextNode](create-text-node.md)
