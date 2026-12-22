---
title: Задать стили Element::setStyle
description: Метод Element::setStyle записывает строку стилей в атрибут style и ничего не возвращает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::setStyle` задает атрибут `style` элемента.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function setStyle($style)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| style\* | `string` | Строка CSS-правил, например `color: red` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод заменяет атрибут целиком: прежние правила не сохраняются.
- Значение записывается через `setAttribute`, поэтому двойные кавычки, `&`, `<` и `>` экранируются при сборке разметки. Одинарные кавычки остаются как есть.
- Элемент должен иметь документ: у элемента, созданного оператором `new`, запись прерывается ошибкой PHP.

## Примеры

**Пример.** Код задает стили и выводит разметку:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'Возврат: ', var_export($div->setStyle('color: red'), true), PHP_EOL;
echo 'Атрибут: ', $div->getAttribute('style'), PHP_EOL;
echo 'Разметка: ', $div->getOuterHTML(), PHP_EOL;
```

Код выведет:

```text
Возврат: NULL
Атрибут: color: red
Разметка: <div style="color: red" />
```

## Смотрите также

- [Получить стили Element::getStyle](get-style.md)
- [Задать атрибут Element::setAttribute](set-attribute.md)
