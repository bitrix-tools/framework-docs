---
title: Удалить атрибут Element::removeAttribute
description: Метод Element::removeAttribute удаляет атрибут по имени и ничего не делает, если атрибута нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::removeAttribute` удаляет атрибут элемента.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function removeAttribute($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя атрибута |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Атрибут ищут сначала методом `getAttributeNode`, поэтому имя сравнивается с учетом регистра.
- Если атрибута нет, метод выходит без ошибки и без изменений в дереве.
- Повторный вызов для удаленного атрибута тоже безопасен.
- Удаление по имени удобнее, чем по узлу: узел искать не нужно.

## Примеры

**Пример.** Код удаляет атрибут дважды и считает оставшиеся:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->setAttribute('data-demo', 'one');

echo 'Возврат: ', var_export($div->removeAttribute('data-demo'), true), PHP_EOL;
echo 'Атрибут: ', var_export($div->hasAttribute('data-demo'), true), PHP_EOL;

echo 'Повтор: ', var_export($div->removeAttribute('data-demo'), true), PHP_EOL;
echo 'Осталось атрибутов: ', count($div->getAttributes()), PHP_EOL;
```

Код выведет:

```text
Возврат: NULL
Атрибут: false
Повтор: NULL
Осталось атрибутов: 0
```

## Смотрите также

- [Удалить узел атрибута Element::removeAttributeNode](remove-attribute-node.md)
- [Получить значение атрибута Element::getAttribute](get-attribute.md)
