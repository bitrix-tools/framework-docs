---
title: Задать менеджер подписей Dispatcher::setSignatureManager
description: Метод Dispatcher::setSignatureManager заменяет менеджер подписей, который диспетчер создает по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::setSignatureManager` задает менеджер подписей. Диспетчер использует его вместо объекта, который создает по умолчанию [getSignatureManager](get-signature-manager.md).

Свой менеджер нужен, когда код подменяет способ подписи. У класса `SignatureManager` для этого есть метод `setSigner`.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function setSignatureManager(SignatureManager $signatureManager)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| signatureManager\* | `Bitrix\Main\UserField\SignatureManager` | Задает менеджер подписей |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Заданный менеджер действует на проверку подписей в методах [createField](create-field.md), [editField](edit-field.md), [deleteField](delete-field.md) и [getResult](get-result.md).
- Метод [addField](add-field.md) подпись не проверяет. Проверка отложена до [getResult](get-result.md).
- Метод не проверяет, что менеджер уже подписывал данные. Подписи, полученные другим менеджером, после замены не пройдут проверку.

## Примеры

**Пример.** Код задает свой менеджер и проверяет, что диспетчер возвращает его:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;
use Bitrix\Main\UserField\SignatureManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$dispatcher = new Dispatcher();
$manager = new SignatureManager();

$dispatcher->setSignatureManager($manager);

var_dump($dispatcher->getSignatureManager() === $manager);
```

Код выведет `bool(true)`.

## Смотрите также

- [getSignatureManager](get-signature-manager.md)
- [getSignature](get-signature.md)
