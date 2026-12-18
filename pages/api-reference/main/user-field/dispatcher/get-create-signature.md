---
title: Получить подпись запроса на изменение поля Dispatcher::getCreateSignature
description: Метод Dispatcher::getCreateSignature подписывает код объекта, чтобы методы createField, editField и deleteField приняли запрос.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::getCreateSignature` возвращает подпись запроса на изменение поля. Такую подпись проверяют методы [createField](create-field.md), [editField](edit-field.md) и [deleteField](delete-field.md).

В подпись попадает только код объекта `ENTITY_ID`. Одна подпись подходит для любого поля этого объекта.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function getCreateSignature(array $fieldParam)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldParam\* | `array` | Задает данные запроса. Метод читает ключ `ENTITY_ID` |

| Ключ | Описание |
| --- | --- |
| ENTITY_ID\*<br>`string` | Задает код объекта, которому принадлежит поле |

## Возвращаемое значение

Метод возвращает строку с подписью.

## Особенности

- Код поля и остальные данные в подпись не попадают. Поэтому один и тот же результат подходит для создания, изменения и удаления разных полей одного объекта.
- Подписанные данные метод сериализует и передает менеджеру подписей. Менеджер подписывает их с солью из функции `bitrix_sessid()`.
- Подпись действует в пределах сессии. В другой сессии проверка не пройдет.

## Примеры

**Пример.** Код получает подпись, создает с ней поле и удаляет его. В конце код сравнивает подписи для разных полей одного объекта:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entityId = 'DEMO_UF_DISPATCHER';
$dispatcher = new Dispatcher();
$signature = $dispatcher->getCreateSignature(['ENTITY_ID' => $entityId]);

$fieldInfo = [
    'ENTITY_ID' => $entityId,
    'FIELD' => 'UF_DEMO_CODE',
    'USER_TYPE_ID' => 'string',
    'MULTIPLE' => 'N',
    'MANDATORY' => 'N',
    'SIGNATURE' => $signature,
];

var_dump($dispatcher->createField($fieldInfo));
var_dump($dispatcher->deleteField($fieldInfo));

var_dump(
    $signature === $dispatcher->getCreateSignature([
        'ENTITY_ID' => $entityId,
        'FIELD' => 'UF_OTHER_CODE',
    ])
);
```

Код выведет:

```text
bool(true)
bool(true)
bool(true)
```

## Смотрите также

- [createField](create-field.md)
- [getSignature](get-signature.md)
