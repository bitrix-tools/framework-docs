---
title: Получить разделитель TimeSigner::getSeparator
description: Метод TimeSigner::getSeparator возвращает разделитель, который отделяет друг от друга строку, срок действия и подпись. По умолчанию это точка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TimeSigner::getSeparator` возвращает разделитель, которым методы [pack](pack.md) и [unpack](unpack.md) соединяют и разбивают значения. Методы [sign](sign.md) и [unsign](unsign.md) отделяют этим разделителем друг от друга строку, срок действия и подпись.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\TimeSigner`:

```php
public function getSeparator()
```

## Возвращаемое значение

Метод возвращает строку-разделитель. По умолчанию — `.`, другой разделитель задает [setSeparator](set-separator.md).

## Примеры

**Пример.** Код выводит разделитель по умолчанию:

```php
<?php
use Bitrix\Main\Security\Sign\TimeSigner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new TimeSigner();

echo $signer->getSeparator();
```

Код выведет `.`.

## Смотрите также

- [TimeSigner::setSeparator](set-separator.md)
