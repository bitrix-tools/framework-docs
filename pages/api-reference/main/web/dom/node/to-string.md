---
title: Получить узел строкой Node::toString
description: 'Метод Node::toString не реализован: он выбрасывает DomException с текстом Not implemented.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::toString` объявлен, но строку узла не возвращает.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function toString()
```

## Возвращаемое значение

Метод ничего не возвращает: он выбрасывает исключение.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `DomException` | Любой вызов, текст сообщения `Not implemented` |

## Особенности

- Метод переопределяет только атрибут `Attr`: он возвращает строку `имя="значение"`.
- Разметку узла собирают методами [getOuterHTML](get-outer-html.md) и [getInnerHTML](get-inner-html.md), целый документ — методом `Document::saveHTML`.
- Тот же текст `Not implemented` выбрасывает [replaceChild](replace-child.md).

## Примеры

**Пример.** Код вызывает метод и перехватывает исключение:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\DomException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

try
{
    echo $div->toString(), PHP_EOL;
}
catch (DomException $exception)
{
    echo 'Исключение: ', $exception->getMessage(), PHP_EOL;
}
```

Код выведет:

```text
Исключение: Not implemented
```

## Смотрите также

- [Получить разметку узла Node::getOuterHTML](get-outer-html.md)
- [Заменить ребенка Node::replaceChild](replace-child.md)
