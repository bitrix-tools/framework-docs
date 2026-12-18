---
title: Разобрать идентификатор Config::unpackId
description: Метод Config::unpackId декодирует идентификатор обратного вызова и записывает модуль, тип и идентификатор объекта в конфигурацию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::unpackId` разбирает идентификатор обратного вызова и записывает полученные значения в конфигурацию. Так `Callback\Controller` восстанавливает модуль и объект, к которым относится письмо.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function unpackId($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `string` | Идентификатор, который вернул [getId](get-id.md) или [generateId](generate-id.md) |

## Возвращаемое значение

Метод возвращает объект `Config`, поэтому вызов можно продолжить другим методом.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | В разобранной строке нет модуля. Исключение бросает [setModuleId](set-module-id.md) |
| `\Bitrix\Main\ArgumentException` | В разобранной строке нет идентификатора объекта и `setEntityId` получает `null`. Исключение бросает [setEntityId](set-entity-id.md) |

## Особенности

Метод делит декодированную строку по символу `/` и передает три части сеттерам модуля, типа и идентификатора объекта. Если тип в строке пустой, [setEntityType](set-entity-type.md) получает пустую строку и сохраняет `null`.

Если в строке меньше двух символов `/`, частей для типа и идентификатора объекта в массиве нет. Обращение к отсутствующим элементам массива PHP отмечает предупреждением, [setEntityId](set-entity-id.md) получает `null` и бросает `ArgumentException`.

## Примеры

**Пример.** Код разбирает идентификатор с типом объекта, затем идентификатор без типа:

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = (new Config())->unpackId(Config::generateId('sender', 'demo_letter', 42));
echo $config->getModuleId() . PHP_EOL;
echo $config->getEntityType() . PHP_EOL;
echo $config->getEntityId() . PHP_EOL;

$withoutType = (new Config())->unpackId(Config::generateId('sender', null, 42));
var_dump($withoutType->getEntityType());
```

Код выведет:

```text
sender
demo_letter
42
NULL
```

## Смотрите также

- [Config::generateId](generate-id.md)
- [Config::verifySignature](verify-signature.md)
