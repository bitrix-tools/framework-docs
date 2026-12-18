---
title: Добавить часть Multipart::addPart
description: Метод Multipart::addPart добавляет часть в конец списка и передает ей текущий перевод строки составной части.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Multipart::addPart` добавляет часть в конец списка вложенных частей. Перед добавлением метод передает части текущий перевод строки составной части.

Сигнатура метода в классе `Bitrix\Main\Mail\Multipart`:

```php
public function addPart(Part $part)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| part\* | `Part` | Часть письма. Принимает и объект `Multipart`, потому что составная часть наследует `Part` |

## Возвращаемое значение

Метод возвращает объект `Multipart`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сохраняет порядок вызовов. В теле части идут в том порядке, в котором их добавили.

Перевод строки часть получает в момент добавления. Если после этого вызвать [setEol](set-eol.md), новый перевод строки получат и уже добавленные части.

## Примеры

**Пример.** Код добавляет две части и выводит тело составной части. В выводе разделитель заменен меткой `[boundary]`.

```php
<?php
use Bitrix\Main\Mail\Multipart;
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$multipart = (new Multipart())->setEol("\n");
$multipart->addPart((new Part())->setBody('Заказ №42 принят'));
$multipart->addPart((new Part())->setBody('Вложение'));

preg_match('/boundary="([^"]+)"/', $multipart->getHeader('Content-Type'), $match);

echo str_replace($match[1], '[boundary]', $multipart->toStringBody());
```

Код выведет:

```text
--[boundary]

Заказ №42 принят


--[boundary]

Вложение


--[boundary]--
```

## Смотрите также

- [Multipart::setEol](set-eol.md)
- [Multipart::toStringBody](to-string-body.md)
- [Part](../part/index.md)
