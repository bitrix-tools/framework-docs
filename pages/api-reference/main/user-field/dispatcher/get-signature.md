---
title: Получить подпись данных поля Dispatcher::getSignature
description: Метод Dispatcher::getSignature подписывает код объекта, код поля, значение и контекст, чтобы метод getResult принял данные поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::getSignature` возвращает подпись данных поля. Подпись подтверждает, что данные поля не изменились по дороге от кода до вывода.

Метод [getResult](get-result.md) проверяет эту подпись, когда выводит поле, добавленное методом [addField](add-field.md).

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function getSignature(array $fieldParam)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldParam\* | `array` | Задает данные поля. Набор ключей — в таблице ниже |

### Ключи массива fieldParam

| Ключ | Описание |
| --- | --- |
| ENTITY_ID\*<br>`string` | Задает код объекта, которому принадлежит поле |
| FIELD\*<br>`string` | Задает код поля |
| VALUE<br>`mixed` | Задает значение поля. Ключ попадает в подпись, только если значение непустое |
| CONTEXT<br>`array` | Задает контекст поля. Ключ попадает в подпись, только если контекст непустой |

## Возвращаемое значение

Метод возвращает строку с подписью.

## Особенности

- В подпись попадают только непустые ключи `VALUE` и `CONTEXT`. Подпись без значения не подойдет к полю со значением.
- Значения ключей метод приводит к строке, а переводы строк `\r\n` заменяет на `\n`.
- Подписанные данные метод сериализует и передает менеджеру подписей. Менеджер подписывает их с солью из функции `bitrix_sessid()`.
- Подпись действует в пределах сессии. В другой сессии проверка не пройдет.

## Примеры

**Пример.** Код подписывает два разных значения и сравнивает подписи:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$dispatcher = new Dispatcher();

$first = $dispatcher->getSignature([
    'ENTITY_ID' => 'DEMO_UF_DISPATCHER',
    'FIELD' => 'UF_DEMO_CODE',
    'VALUE' => 'кг',
]);

$second = $dispatcher->getSignature([
    'ENTITY_ID' => 'DEMO_UF_DISPATCHER',
    'FIELD' => 'UF_DEMO_CODE',
    'VALUE' => 'л',
]);

var_dump($dispatcher->getSignatureManager()->validateSignature(
    serialize([
        'ENTITY_ID' => 'DEMO_UF_DISPATCHER',
        'FIELD' => 'UF_DEMO_CODE',
        'VALUE' => 'кг',
    ]),
    $first
));
var_dump($first !== $second);
```

Код выведет:

```text
bool(true)
bool(true)
```

## Смотрите также

- [getCreateSignature](get-create-signature.md)
- [addField](add-field.md)
- [getSignatureManager](get-signature-manager.md)
