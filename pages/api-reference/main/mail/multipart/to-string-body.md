---
title: Получить тело части Multipart::toStringBody
description: Метод Multipart::toStringBody возвращает тело составной части. Без частей он возвращает пустую строку, с одной частью — тело этой части, с двумя и более — тело с разделителями.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Multipart::toStringBody` возвращает тело строкой. Результат зависит от числа вложенных частей. Без частей метод возвращает пустую строку, с одной частью — тело этой части, с двумя и более — тело с разделителями между частями.

Сигнатура метода в классе `Bitrix\Main\Mail\Multipart`:

```php
public function toStringBody()
```

## Возвращаемое значение

| Частей | Что возвращает |
| --- | --- |
| Ноль | Пустую строку |
| Одна | Тело единственной части без разделителей и без заголовков составной части |
| Две и более | Тело, где каждая часть начинается строкой `--<разделитель>`, а заканчивается тело строкой `--<разделитель>--` |

## Особенности

При двух и более частях метод приводит каждую часть к строке. Поэтому в теле каждой части идут ее заголовки, перевод строки и тело. Заголовки самой составной части в тело не попадают.

Разделитель метод берет из метода `getBoundary`. Если тип части меняли через [setContentType](set-content-type.md), меняется и строка разделителя в теле.

## Примеры

**Пример.** Код проверяет пустой объект, затем выводит тело объекта с одной частью и объекта с двумя частями. В выводе разделитель заменен меткой `[boundary]`.

```php
<?php
use Bitrix\Main\Mail\Multipart;
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new Multipart();
echo 'Пусто: ';
var_dump($empty->toStringBody() === '');

$single = (new Multipart())->setEol("\n");
$single->addPart((new Part())->setBody('Заказ №42 принят'));
preg_match('/boundary="([^"]+)"/', $single->getHeader('Content-Type'), $singleMatch);
echo "Одна часть:\n";
echo str_replace($singleMatch[1], '[boundary]', $single->toStringBody());

$double = (new Multipart())->setEol("\n");
$double->addPart((new Part())->setBody('Заказ №42 принят'));
$double->addPart((new Part())->setBody('Вторая часть'));
preg_match('/boundary="([^"]+)"/', $double->getHeader('Content-Type'), $doubleMatch);
echo "Две части:\n";
echo str_replace($doubleMatch[1], '[boundary]', $double->toStringBody());
```

Код выведет:

```text
Пусто: bool(true)
Одна часть:
Заказ №42 принят


Две части:
--[boundary]

Заказ №42 принят


--[boundary]

Вторая часть


--[boundary]--
```

## Смотрите также

- [Multipart::toStringHeaders](to-string-headers.md)
- [Multipart::addPart](add-part.md)
- [Part::toStringBody](../part/to-string-body.md)
