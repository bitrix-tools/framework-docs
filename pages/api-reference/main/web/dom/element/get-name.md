---
title: Получить имя поля Element::getName
description: Метод Element::getName возвращает значение атрибута name или null, если атрибута нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::getName` возвращает значение атрибута `name`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function getName()
```

## Возвращаемое значение

Строка со значением атрибута `name` или `null`, если атрибута нет.

## Особенности

- Атрибут `name` есть у полей формы и у некоторых других элементов. У блока или абзаца его обычно не ставят, и метод вернет `null`.
- По этому атрибуту ищет метод `getElementsByName` у документа.

## Примеры

**Пример.** Код читает имя поля до и после установки:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$input = $document->createElement('input');

echo 'Без атрибута: ', var_export($input->getName(), true), PHP_EOL;

$input->setName('demo-email');

echo 'С атрибутом: ', $input->getName(), PHP_EOL;
```

Код выведет:

```text
Без атрибута: NULL
С атрибутом: demo-email
```

## Смотрите также

- [Задать имя поля Element::setName](set-name.md)
- [Получить идентификатор Element::getId](get-id.md)
