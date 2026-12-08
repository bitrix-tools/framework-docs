---
title: Задать идентификатор записи AddResult::setId
description: Метод AddResult::setId сохраняет в результат первичный ключ из одного поля ID.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AddResult::setId` сохраняет в результат первичный ключ вида `['ID' => $id]`. Метод нужен, если код сам собирает результат добавления, например в своей операции, которая возвращает `AddResult`. Сам `DataManager::add` ключ сохраняет методом [setPrimary](set-primary.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Data\AddResult`:

```php
public function setId($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `mixed` | Задает значение поля `ID`. Метод не проверяет значение и заменяет ранее сохраненный ключ целиком |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код создает результат, задает идентификатор и читает его двумя способами:

```php
<?php
use Bitrix\Main\ORM\Data\AddResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new AddResult();
$result->setId(7);

var_dump($result->getId(), $result->getPrimary());
```

Код выведет:

```text
int(7)
array(1) {
  ["ID"]=>
  int(7)
}
```

## Смотрите также

- [AddResult::getId](get-id.md)
- [AddResult::setPrimary](set-primary.md)
