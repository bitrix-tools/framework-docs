---
title: Получить идентификатор нумератора Numerator::getId
description: Метод Numerator::getId возвращает идентификатор сохраненного или загруженного нумератора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::getId` возвращает идентификатор нумератора. Идентификатор передают в [update](update.md) и [delete](delete.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public function getId()
```

## Возвращаемое значение

- Число — после [save](save.md) нового нумератора.
- Строка с числом — после [load](load.md) и [loadByCode](load-by-code.md).
- `null` — для объекта из [create](create.md), который еще не сохранен.

## Примеры

**Пример.** Код загружает нумератор с кодом `vendor_module_doc` и выводит его идентификатор. Нумератор создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    echo (int)$numerator->getId();
}
```

Код выведет идентификатор нумератора.

## Смотрите также

- [Numerator::save](save.md)
- [Numerator::update](update.md)
