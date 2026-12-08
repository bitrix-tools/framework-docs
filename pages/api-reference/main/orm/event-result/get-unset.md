---
title: Получить поля, которые нужно убрать из операции EventResult::getUnset
description: Метод ORM\EventResult::getUnset возвращает имена полей, которые обработчик события ORM задал, чтобы убрать их из данных операции.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventResult::getUnset` возвращает имена полей, которые обработчик задал методами [unsetFields](unset-fields.md) и [unsetField](unset-field.md). Методы [Event::mergeObjectFields](../event/merge-object-fields.md) и [Event::mergeFields](../event/merge-fields.md) читают через него, какие поля убрать.

Сигнатура метода в классе `Bitrix\Main\ORM\EventResult`:

```php
public function getUnset()
```

## Возвращаемое значение

Метод возвращает массив имен полей в порядке добавления. Если поля не задавали, результат — пустой массив.

## Примеры

**Пример.** Код задает список полей, добавляет к нему еще одно и выводит итоговый список:

```php
<?php
use Bitrix\Main\ORM\EventResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new EventResult();
$result->unsetFields(['CODE']);
$result->unsetField('NAME');

echo implode(', ', $result->getUnset());
```

Код выведет `CODE, NAME`.

## Смотрите также

- [EventResult::unsetFields](unset-fields.md)
- [EventResult::unsetField](unset-field.md)
- [EventResult::getModified](get-modified.md)
