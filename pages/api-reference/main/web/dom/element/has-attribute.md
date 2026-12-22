---
title: Проверить наличие атрибута Element::hasAttribute
description: Метод Element::hasAttribute проверяет, есть ли у элемента атрибут с указанным именем; регистр имени важен.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::hasAttribute` проверяет, есть ли у элемента атрибут.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function hasAttribute($attributeName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| attributeName\* | `string` | Имя атрибута |

## Возвращаемое значение

`true` — атрибут есть, `false` — атрибута нет.

## Особенности

- Имя сравнивается точно, с учетом регистра: `class` и `CLASS` считаются разными именами.
- Имена атрибутов хранятся в нижнем регистре: к нему их приводят и разбор разметки, и `setAttribute`. Поэтому атрибут ищут строчными буквами.
- Атрибут с пустым значением существует: `value=""` дает `true`.
- Если у элемента нет ни одного атрибута, метод возвращает `false`, не проверяя имя.

## Примеры

**Пример.** Код проверяет атрибут в трех написаниях:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->setAttribute('data-demo', 'one');

echo 'Точное имя: ', var_export($div->hasAttribute('data-demo'), true), PHP_EOL;
echo 'Другой регистр: ', var_export($div->hasAttribute('DATA-DEMO'), true), PHP_EOL;
echo 'Нет атрибута: ', var_export($div->hasAttribute('data-missing'), true), PHP_EOL;
```

Код выведет:

```text
Точное имя: true
Другой регистр: false
Нет атрибута: false
```

## Смотрите также

- [Получить значение атрибута Element::getAttribute](get-attribute.md)
- [Задать атрибут Element::setAttribute](set-attribute.md)
