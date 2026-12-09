---
title: Получить хеш счетчика Hashable::getHash
description: Метод Hashable::getHash возвращает хеш, по которому нумератор выбирает счетчик последовательного номера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Hashable::getHash` возвращает хеш, по которому нумератор выбирает счетчик. Нумератор вызывает метод в [Numerator::setHash](../numerator/set-hash.md) и в [Numerator::load](../numerator/load.md), если вторым параметром передан объект `Hashable`.

Сигнатура метода в интерфейсе `Bitrix\Main\Numerator\Hashable`:

```php
public function getHash();
```

## Возвращаемое значение

Реализация возвращает хеш — строку или целое число, например `COMPANY_64`. Значения других типов нумератор пропускает и берет общий счетчик.

## Примеры

**Пример.** Класс `UserHash` возвращает хеш по идентификатору пользователя. У каждого пользователя свой счетчик номеров. Нумератор с кодом `vendor_module_doc` создан в примере на странице [Numerator](../numerator/index.md):

```php
<?php
use Bitrix\Main\Numerator\Hashable;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class UserHash implements Hashable
{
    public function __construct(private int $userId)
    {
    }

    public function getHash()
    {
        return 'USER_' . $this->userId;
    }
}

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    $numerator->setHash(new UserHash(42));
    echo $numerator->getNext();
}
```

При первом вызове для пользователя код выведет `DOC-00001`.

## Смотрите также

- [Hashable](index.md)
- [Numerator::setHash](../numerator/set-hash.md)
