---
title: Соединить значения TimeSigner::pack
description: Метод TimeSigner::pack соединяет значения массива в одну строку через разделитель объекта TimeSigner.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TimeSigner::pack` соединяет значения массива в одну строку через разделитель объекта. Так [sign](sign.md) соединяет строку, срок действия и подпись. Метод [unpack](unpack.md) разбивает строку обратно.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\TimeSigner`:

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

- Метод не подписывает значения и не проверяет их.
- Разделитель допустим только в первом значении, в остальных значениях он сдвинет границы частей. Подробнее — на странице [Signer::pack](../signer/pack.md).

## Примеры

**Пример.** Код собирает подписанное значение из строки, срока и подписи, которые получил раздельно, и проверяет его методом `unsign`:

```php
<?php
use Bitrix\Main\Security\Sign\TimeSigner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new TimeSigner();
$expires = time() + 3600;
$signature = $signer->getSignature('kg', $expires);

$signed = $signer->pack(['kg', $expires, $signature]);

echo $signer->unsign($signed);
```

Код выведет `kg`.

## Смотрите также

- [TimeSigner::unpack](unpack.md)
- [TimeSigner::setSeparator](set-separator.md)
- [Signer::pack](../signer/pack.md)
