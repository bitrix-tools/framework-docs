---
title: Задать идентификатор Element::setId
description: Метод Element::setId записывает атрибут id и ничего не возвращает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::setId` задает атрибут `id` элемента.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function setId($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `string` | Новый идентификатор |

## Возвращаемое значение

Метод ничего не возвращает. Цепочку вызовов он не поддерживает.

## Особенности

- Метод работает через `setAttribute`: прежнее значение заменяется, новое экранируется при сборке разметки.
- Элемент должен быть создан методом документа или получен из разобранного дерева. У элемента, созданного оператором `new`, документа нет, и запись атрибута прерывается ошибкой PHP.
- Идентификатор не обязан быть уникальным. Повтор значения не проверяется, и поиск по документу вернет первый подходящий элемент.

## Примеры

**Пример.** Код задает идентификатор и заменяет его:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'Возврат: ', var_export($div->setId('order'), true), PHP_EOL;
echo 'id: ', $div->getAttribute('id'), PHP_EOL;

$div->setId('order-42');

echo 'После замены: ', $div->getId(), PHP_EOL;
```

Код выведет:

```text
Возврат: NULL
id: order
После замены: order-42
```

## Смотрите также

- [Получить идентификатор Element::getId](get-id.md)
- [Задать атрибут Element::setAttribute](set-attribute.md)
