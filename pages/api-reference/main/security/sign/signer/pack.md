---
title: Соединить значения Signer::pack
description: Метод Signer::pack соединяет значения массива в одну строку через разделитель объекта Signer.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Signer::pack` соединяет значения массива в одну строку через разделитель объекта. Так [sign](sign.md) соединяет строку и подпись. Метод [unpack](unpack.md) разбивает строку обратно.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\Signer`:

```php
public function pack(array $values)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| values\* | `array` | Задает значения, которые нужно соединить |

## Возвращаемое значение

Метод возвращает строку из значений массива через разделитель. Разделитель по умолчанию — точка, другой задает [setSeparator](set-separator.md).

## Особенности

Метод соединяет значения функцией PHP `join` и не проверяет, есть ли в значениях сам разделитель. Метод [unpack](unpack.md) разбивает строку с конца и оставляет лишние разделители в первой части. Поэтому разделитель допустим только в первом значении, в остальных значениях он сдвинет границы частей.

## Примеры

**Пример.** Код соединяет три значения и разбивает строку обратно:

```php
<?php
use Bitrix\Main\Security\Sign\Signer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new Signer();
$packed = $signer->pack(['kg', 'g', 'mg']);

echo $packed . PHP_EOL;
echo implode(', ', $signer->unpack($packed, 3));
```

Код выведет:

```text
kg.g.mg
kg, g, mg
```

## Смотрите также

- [Signer::unpack](unpack.md)
- [Signer::setSeparator](set-separator.md)
