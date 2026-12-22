---
title: Получить значение атрибута Element::getAttribute
description: Метод Element::getAttribute возвращает значение атрибута по имени или null, если атрибута нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::getAttribute` возвращает значение атрибута.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function getAttribute($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя атрибута |

## Возвращаемое значение

Строка со значением атрибута или `null`, если атрибута нет.

## Особенности

- Пустое значение атрибута возвращается пустой строкой, а не `null`: `null` означает, что атрибута нет.
- Имена атрибутов хранятся в нижнем регистре: к нему их приводят и разбор разметки, и `setAttribute`. Имя для поиска метод не приводит, поэтому передавайте его строчными буквами.
- Метод не возвращает значение по умолчанию: проверять отсутствие атрибута нужно сравнением с `null`.
- На методе построены `getId`, `getName`, `getStyle` и `getClassName`.

## Примеры

**Пример.** Код читает значение точным именем и именем в другом регистре:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->setAttribute('data-demo', 'one');

echo 'Точное имя: ', var_export($div->getAttribute('data-demo'), true), PHP_EOL;
echo 'Другой регистр: ', var_export($div->getAttribute('DATA-DEMO'), true), PHP_EOL;

$div->removeAttribute('data-demo');

echo 'После удаления: ', var_export($div->getAttribute('data-demo'), true), PHP_EOL;
```

Код выведет:

```text
Точное имя: 'one'
Другой регистр: NULL
После удаления: NULL
```

## Смотрите также

- [Проверить наличие атрибута Element::hasAttribute](has-attribute.md)
- [Удалить атрибут Element::removeAttribute](remove-attribute.md)
