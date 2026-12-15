---
title: Задать разделитель TimeSigner::setSeparator
description: Метод TimeSigner::setSeparator задает разделитель строки, срока действия и подписи для методов sign, unsign, pack и unpack.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TimeSigner::setSeparator` задает разделитель, которым методы [pack](pack.md) и [unpack](unpack.md) соединяют и разбивают значения. Методы [sign](sign.md) и [unsign](unsign.md) отделяют этим разделителем друг от друга строку, срок действия и подпись.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\TimeSigner`:

```php
public function setSeparator($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает разделитель. Используйте один символ, который не встречается в шестнадцатеричной подписи |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `TimeSigner`, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Разделитель не строка |

## Особенности

- Метод не проверяет длину и состав разделителя.
- С разделителем длиннее одного символа [unsign](unsign.md) не примет строку, которую подписал [sign](sign.md), и выбросит `BadSignatureException`. Причина описана на странице [Signer::setSeparator](../signer/set-separator.md).
- Подписывайте и проверяйте строку с одним и тем же разделителем.

## Примеры

**Пример.** Код подписывает строку на час с разделителем `-`, считает части подписанного значения и проверяет его:

```php
<?php
use Bitrix\Main\Security\Sign\TimeSigner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer =
    (new TimeSigner())
        ->setSeparator('-')
;

$signed = $signer->sign('kg', '+1 hour');

echo count(explode('-', $signed)) . PHP_EOL;
echo $signer->unsign($signed);
```

Код выведет:

```text
3
kg
```

## Смотрите также

- [TimeSigner::getSeparator](get-separator.md)
- [TimeSigner::unpack](unpack.md)
