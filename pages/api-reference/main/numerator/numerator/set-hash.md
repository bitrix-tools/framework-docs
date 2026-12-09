---
title: Выбрать счетчик по хешу Numerator::setHash
description: Метод Numerator::setHash выбирает счетчик нумератора по хешу объекта, который реализует интерфейс Hashable.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::setHash` выбирает счетчик нумератора по хешу объекта [Hashable](../hashable/index.md). Нумератор с `{NUMBER}` ведет отдельный счетчик для каждого хеша, например для каждой компании.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public function setHash($hashable)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| hashable\* | `Bitrix\Main\Numerator\Hashable` | Задает объект, метод `getHash` которого возвращает хеш счетчика |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Значения, которые не реализуют `Hashable`, метод пропускает. Строку или число передайте параметром метода [getNext](get-next.md).
- Объект нумератора выбирает счетчик один раз. Если хеш уже передан в [load](load.md), `getNext` или другой метод со счетчиком, вызов `setHash` ничего не меняет.

## Примеры

**Пример.** Класс `CompanyHash` возвращает хеш по идентификатору компании. Код выдает номер из счетчика компании. Нумератор с кодом `vendor_module_doc` создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Hashable;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class CompanyHash implements Hashable
{
    public function __construct(private int $companyId)
    {
    }

    public function getHash()
    {
        return 'COMPANY_' . $this->companyId;
    }
}

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    $numerator->setHash(new CompanyHash(64));
    echo $numerator->getNext();
}
```

При первом вызове для компании код выведет `DOC-00001`.

## Смотрите также

- [Hashable](../hashable/index.md)
- [Numerator::getNext](get-next.md)
- [Использовать хеш](../../../../advanced/numerator.md#hash)
