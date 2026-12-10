---
title: Получить сигнатуру кода доступа AccessCode::getSignature
description: Метод AccessCode::getSignature возвращает сигнатуру кода доступа — префикс и идентификатор без суффикса, например SG7 для кода SG7_K. Для нераспознанного кода возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessCode::getSignature` возвращает сигнатуру кода доступа — префикс и идентификатор без суффикса. Например, у кода `SG7_K` сигнатура `SG7`. Метод [UserModel::getAccessCodes](../user/user-model/get-access-codes.md) добавляет сигнатуры к кодам пользователя.

Сигнатура метода в классе `Bitrix\Main\Access\AccessCode`:

```php
public function getSignature(): ?string
```

## Возвращаемое значение

Метод возвращает строку из префикса и идентификатора или `null`, если конструктор не распознал код.

## Особенности

Метод склеивает результаты [getEntityPrefix](get-entity-prefix.md) и [getEntityId](get-entity-id.md), поэтому сигнатура не всегда совпадает с исходным кодом:

- метод отбрасывает суффикс, например `SG7_K` → `SG7` и `SU3_M` → `SU3`,
- код без числа получает `0`, например `AE` → `AE0`,
- ведущие нули пропадают, например `U007` → `U7`.

## Примеры

**Пример.** Код выводит сигнатуры нескольких кодов доступа:

```php
<?php
use Bitrix\Main\Access\AccessCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['SG7_K', 'AE', 'U007', 'X1'] as $code)
{
    echo $code . ': ' . var_export((new AccessCode($code))->getSignature(), true) . PHP_EOL;
}
```

Код выведет:

```text
SG7_K: 'SG7'
AE: 'AE0'
U007: 'U7'
X1: NULL
```

## Смотрите также

- [AccessCode::getEntityPrefix](get-entity-prefix.md)
- [AccessCode::getEntityId](get-entity-id.md)
- [UserModel::getAccessCodes](../user/user-model/get-access-codes.md)
