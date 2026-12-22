---
title: Задать имя поля Element::setName
description: Метод Element::setName записывает атрибут name и ничего не возвращает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::setName` задает атрибут `name` элемента.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function setName($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `string` | Новое значение атрибута `name` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Имя параметра в объявлении (`$id`) не совпадает со смыслом: это значение атрибута `name`, а не идентификатор.
- Элемент должен иметь документ: у элемента, созданного оператором `new`, запись атрибута прерывается ошибкой PHP.

## Примеры

**Пример.** Код задает имя поля и выводит разметку элемента:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$input = $document->createElement('input');

$input->setName('demo-email');

echo 'getName: ', $input->getName(), PHP_EOL;
echo 'Атрибут: ', $input->getAttribute('name'), PHP_EOL;
echo 'Разметка: ', $input->getOuterHTML(), PHP_EOL;
```

Код выведет:

```text
getName: demo-email
Атрибут: demo-email
Разметка: <input name="demo-email" />
```

## Смотрите также

- [Получить имя поля Element::getName](get-name.md)
- [Задать атрибут Element::setAttribute](set-attribute.md)
