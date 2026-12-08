---
title: Получить разделитель Signer::getSeparator
description: Метод Signer::getSeparator возвращает разделитель, который отделяет строку от подписи. По умолчанию это точка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Signer::getSeparator` возвращает разделитель, которым методы [pack](pack.md) и [unpack](unpack.md) соединяют и разбивают значения. Методы [sign](sign.md) и [unsign](unsign.md) через них отделяют строку от подписи.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\Signer`:

```php
public function getSeparator()
```

## Возвращаемое значение

Метод возвращает строку-разделитель. По умолчанию — `.`, другой разделитель задает [setSeparator](set-separator.md).

## Примеры

**Пример.** Код выводит разделитель по умолчанию:

```php
<?php
use Bitrix\Main\Security\Sign\Signer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new Signer();

echo $signer->getSeparator();
```

Код выведет `.`.

## Смотрите также

- [Signer::setSeparator](set-separator.md)
