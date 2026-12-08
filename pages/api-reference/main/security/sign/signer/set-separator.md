---
title: Задать разделитель Signer::setSeparator
description: Метод Signer::setSeparator задает разделитель строки и подписи для методов sign, unsign, pack и unpack.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Signer::setSeparator` задает разделитель, которым методы [pack](pack.md) и [unpack](unpack.md) соединяют и разбивают значения. Методы [sign](sign.md) и [unsign](unsign.md) отделяют этим разделителем строку от подписи.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\Signer`:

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

Метод возвращает тот же объект `Signer`, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Разделитель не строка |

## Особенности

- Метод не проверяет длину и состав разделителя.
- Разделитель длиннее одного символа ломает [unpack](unpack.md) с лимитом, отличным от `0`. Метод отрезает после найденного разделителя только один символ, остальные символы разделителя попадают в начало последней части. Поэтому [unsign](unsign.md) не примет строку, которую подписал [sign](sign.md) с таким разделителем, и выбросит `BadSignatureException`.
- Подписывайте и проверяйте строку с одним и тем же разделителем.

## Примеры

**Пример.** Код подписывает строку с разделителем `|` и проверяет подпись:

```php
<?php
use Bitrix\Main\Security\Sign\Signer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer =
    (new Signer())
        ->setKey('demo-key')
        ->setSeparator('|')
;

$signed = $signer->sign('kg');

echo $signed . PHP_EOL;
echo $signer->unsign($signed);
```

Код выведет:

```text
kg|7ded01724a1f7e7060865fb291d675b11e3bbdbc219a1f38f9dbc391de596007
kg
```

## Смотрите также

- [Signer::getSeparator](get-separator.md)
- [Signer::unpack](unpack.md)
