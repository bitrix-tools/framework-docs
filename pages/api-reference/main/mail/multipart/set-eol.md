---
title: Задать перевод строки Multipart::setEol
description: Метод Multipart::setEol записывает перевод строки части и передает его всем вложенным частям, которые уже добавлены.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Multipart::setEol` записывает перевод строки части. Тот же перевод строки получают вложенные части, которые уже добавлены в объект. Части, добавленные позже, получают его в [addPart](add-part.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Multipart`:

```php
public function setEol($eol)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| eol\* | `string` | Перевод строки, например `"\n"` или `"\r\n"` |

## Возвращаемое значение

Метод возвращает объект `Multipart`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сначала записывает перевод строки в объект через родительский `Part::setEol`, а затем передает его каждой вложенной части. Значение берется из метода [getEol](../part/get-eol.md), а не из аргумента, но после записи они совпадают.

## Примеры

**Пример.** Код добавляет первую часть, меняет перевод строки на `"\n"` и добавляет вторую часть. Затем выводит перевод строки каждой части в шестнадцатеричном виде.

```php
<?php
use Bitrix\Main\Mail\Multipart;
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$multipart = new Multipart();
echo bin2hex($multipart->getEol()), PHP_EOL;

$first = (new Part())->setBody('Первая часть');
$multipart->addPart($first);

$multipart->setEol("\n");

$second = (new Part())->setBody('Вторая часть');
$multipart->addPart($second);

echo bin2hex($first->getEol()), PHP_EOL;
echo bin2hex($second->getEol());
```

Код выведет:

```text
0d0a
0a
0a
```

## Смотрите также

- [Multipart::addPart](add-part.md)
- [Part::getEol](../part/get-eol.md)
- [Part::setEol](../part/set-eol.md)
