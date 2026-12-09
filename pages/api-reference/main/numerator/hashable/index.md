---
title: Hashable — интерфейс объекта с хешем счетчика
description: Интерфейс Bitrix\Main\Numerator\Hashable реализует объект, который сообщает нумератору хеш счетчика, например идентификатор компании.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Numerator`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `Hashable` реализует объект, для которого выдают номер, если номера нужно вести отдельным счетчиком для каждой компании, пользователя или другого признака. Метод `getHash` объекта возвращает хеш, по которому нумератор с `{NUMBER}` выбирает счетчик.

Объект `Hashable` передают в [Numerator::setHash](../numerator/set-hash.md) или вторым параметром [Numerator::load](../numerator/load.md). Если хеш — готовая строка или число, интерфейс не нужен. Передайте хеш параметром [Numerator::getNext](../numerator/get-next.md).

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getHash](get-hash.md) | Возвращает хеш счетчика | |

## Примеры

**Пример.** Класс `CompanyHash` возвращает хеш по идентификатору компании. Нумератор получает объект в `load` и выдает номер из счетчика компании. Нумератор с кодом `vendor_module_doc` создан в примере на странице [Numerator](../numerator/index.md):

```php
<?php
use Bitrix\Main\Numerator\Hashable;
use Bitrix\Main\Numerator\Model\NumeratorTable;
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

$numerator = Numerator::load(NumeratorTable::getIdByCode('vendor_module_doc'), new CompanyHash(64));
if ($numerator !== null)
{
    echo $numerator->getNext();
}
```

При первом вызове для компании код выведет `DOC-00001`.

## Смотрите также

- [Numerator::setHash](../numerator/set-hash.md)
- [Использовать хеш](../../../../advanced/numerator.md#hash)
