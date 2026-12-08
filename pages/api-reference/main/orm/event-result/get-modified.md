---
title: Получить новые значения полей EventResult::getModified
description: Метод ORM\EventResult::getModified возвращает значения полей, которые обработчик события ORM задал методом modifyFields.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventResult::getModified` возвращает значения полей, которые обработчик задал методом [modifyFields](modify-fields.md). Методы [Event::mergeObjectFields](../event/merge-object-fields.md) и [Event::mergeFields](../event/merge-fields.md) читают через него изменения каждого обработчика.

Сигнатура метода в классе `Bitrix\Main\ORM\EventResult`:

```php
public function getModified()
```

## Возвращаемое значение

Метод возвращает массив `имя поля => значение` из последнего вызова `modifyFields`. Если `modifyFields` не вызывали, результат — пустой массив.

## Примеры

**Пример.** Код дважды вызывает `modifyFields` и выводит итоговый набор изменений:

```php
<?php
use Bitrix\Main\ORM\EventResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new EventResult();
$result->modifyFields(['CODE' => 'kg']);
$result->modifyFields(['NAME' => 'Kilogram']);

var_dump($result->getModified());
```

Код выведет:

```text
array(1) {
  ["NAME"]=>
  string(8) "Kilogram"
}
```

Второй вызов заменил первый набор, поэтому поля `CODE` в результате нет.

## Смотрите также

- [EventResult::modifyFields](modify-fields.md)
- [EventResult::getUnset](get-unset.md)
