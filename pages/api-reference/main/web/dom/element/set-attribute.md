---
title: Задать атрибут Element::setAttribute
description: Метод Element::setAttribute записывает атрибут по имени, создавая узел атрибута или заменяя значение существующего.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::setAttribute` задает значение атрибута.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function setAttribute($name, $value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя атрибута |
| value\* | `string` | Значение атрибута |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если атрибута нет, метод создает узел методом `createAttribute` у документа элемента. Поэтому элемент без документа записать атрибут не может: вызов прерывается ошибкой PHP, потому что документа нет.
- Если атрибут есть, метод заменяет значение у существующего узла и не создает новый.
- Имя нового атрибута приводится к нижнему регистру, поэтому `Class` и `class` — один атрибут `class`.
- На методе построены `setId`, `setName`, `setStyle`, `setClassName` и `setClassList`.

## Примеры

**Пример.** Код задает атрибут и заменяет его значение:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'Возврат: ', var_export($div->setAttribute('class', 'card'), true), PHP_EOL;
echo 'Значение: ', $div->getAttribute('class'), PHP_EOL;

$div->setAttribute('class', 'card active');

echo 'После замены: ', $div->getAttribute('class'), PHP_EOL;
```

Код выведет:

```text
Возврат: NULL
Значение: card
После замены: card active
```

## Смотрите также

- [Получить значение атрибута Element::getAttribute](get-attribute.md)
- [Проверить наличие атрибута Element::hasAttribute](has-attribute.md)
