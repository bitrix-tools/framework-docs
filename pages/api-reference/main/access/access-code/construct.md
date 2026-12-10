---
title: Разобрать код доступа AccessCode::__construct
description: Конструктор AccessCode создает объект и сразу разбирает код доступа на тип объекта, префикс и идентификатор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `AccessCode::__construct` создает объект и сразу разбирает код доступа. Части кода возвращают методы [getEntityType](get-entity-type.md), [getEntityPrefix](get-entity-prefix.md), [getEntityId](get-entity-id.md) и [getSignature](get-signature.md).

Сигнатура метода в классе `Bitrix\Main\Access\AccessCode`:

```php
public function __construct(string $accessCode)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| accessCode\* | `string` | Задает код доступа, например `U1`, `G1` или `DR15` |

## Особенности

- Конструктор не выбрасывает исключение, если код не подходит ни под один формат. В этом случае методы объекта возвращают тип `other`, пустой префикс, идентификатор `0` и сигнатуру `null`. Чтобы отличить такой код от распознанного, проверьте его методом [isValid](is-valid.md) или сравните результат [getSignature](get-signature.md) с `null`.
- Список форматов, которые распознает конструктор, — в разделе [Форматы кодов](index.md#formats) на странице класса.

## Примеры

**Пример.** Пример разбирает код доступа `DR15` и строку `X1`, которая не подходит ни под один формат:

```php
<?php
use Bitrix\Main\Access\AccessCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$department = new AccessCode('DR15');
echo $department->getEntityType() . ' ' . $department->getEntityId() . PHP_EOL;

$unknown = new AccessCode('X1');
echo $unknown->getEntityType() . ' ' . $unknown->getEntityId() . PHP_EOL;
```

Код выведет:

```text
departments 15
other 0
```

## Смотрите также

- [AccessCode::isValid](is-valid.md)
- [AccessCode::getSignature](get-signature.md)
