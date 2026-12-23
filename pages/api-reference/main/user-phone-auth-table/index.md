---
title: UserPhoneAuthTable — ORM-класс номеров телефонов для авторизации
description: Класс Bitrix\Main\UserPhoneAuthTable хранит номер телефона пользователя для входа по коду из СМС, секрет для генерации кодов и состояние подтверждения номера.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UserPhoneAuthTable` — ORM-класс номеров телефонов для авторизации. Одна запись — номер одного пользователя. По этому номеру пользователь входит на сайт и восстанавливает пароль кодом из СМС.

Методы `getList`, `getRowById` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают номер пользователя и состояние его подтверждения. Связь `PHONE_AUTH` класса [UserTable](../user-table/index.md) выбирает те же данные вместе с полями пользователя.

Чтобы задать или сменить номер, передайте ключ `PHONE_NUMBER` в метод `CUser::Add` или `CUser::Update` классического API. Если номер изменился, метод `CUser::Update` удаляет прежнюю запись и добавляет новую. Для пустого номера метод только удаляет запись. Метод `CUser::Delete` удаляет запись пользователя. Методы `CUser::SendPhoneCode` и `CUser::VerifyPhoneCode` отправляют и проверяют коды из СМС.

Методы класса приводят номер к единому виду и проверяют его:

- [normalizePhoneNumber](normalize-phone-number.md) приводит номер к формату E.164, например `+442000000000`,
- [validatePhoneNumber](validate-phone-number.md) проверяет номер по правилам нумерации страны.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [validatePhoneNumber](validate-phone-number.md) | Проверяет номер телефона как валидатор поля `PHONE_NUMBER` | |
| [normalizePhoneNumber](normalize-phone-number.md) | Приводит номер телефона к формату E.164 | |

## Как класс обрабатывает номер {#phone-processing}

Класс объявляет обработчики `onBeforeAdd` и `onBeforeUpdate`. Перед записью через `add` или `update` они заменяют значение `PHONE_NUMBER` результатом метода [normalizePhoneNumber](normalize-phone-number.md). Для номера без кода страны `normalizePhoneNumber` берет страну по умолчанию. Ее возвращает метод [Parser::getDefaultCountry](../phone-number/parser/get-default-country.md), а задает параметр `phone_number_default_country` главного модуля.

После этого ORM проверяет номер тремя валидаторами в таком порядке:

1. [LengthValidator](../orm/fields/validators/length-validator/index.md) — номер не пустой. Иначе валидатор возвращает ошибку «Номер телефона не может быть пустым.».
2. [validatePhoneNumber](validate-phone-number.md) — номер соответствует правилам нумерации страны. Иначе валидатор возвращает ошибку «Указан некорректный номер телефона.».
3. `Bitrix\Main\ORM\Fields\Validators\UniqueValidator` — номер не принадлежит другому пользователю. Иначе валидатор возвращает ошибку «Пользователь с номером телефона #VALUE# уже существует.», где вместо `#VALUE#` стоит номер.

ORM запускает все три валидатора, поэтому для пустого номера результат содержит две ошибки — первого и второго валидатора. Тексты ошибок зависят от языка сайта.

Метод `normalizePhoneNumber` оставляет как есть номер, который не прошел проверку [PhoneNumber::isValid](../phone-number/phone-number/is-valid.md). Такой номер не пройдет проверку вторым валидатором, и ORM не сохранит запись.

## Поля {#fields}

| Поле | Тип | Описание |
| --- | --- | --- |
| `USER_ID` | `IntegerField` | Идентификатор пользователя. Первичный ключ |
| `PHONE_NUMBER` | `StringField` | Номер телефона в формате E.164, например `+442000000000`. Номер уникален среди всех пользователей |
| `OTP_SECRET` | [`SecretField`](../orm/fields/secret-field/index.md) | Секрет, из которого метод `CUser::GeneratePhoneCode` получает одноразовый код. При добавлении записи ORM заполняет поле случайными 20 байтами. Если для поля включено шифрование, ORM хранит значение зашифрованным |
| `ATTEMPTS` | `IntegerField` | Число неверных попыток ввести код, по умолчанию — `0`. После трех неверных попыток метод `CUser::VerifyPhoneCode` не принимает код. Метод `CUser::GeneratePhoneCode` сбрасывает счетчик |
| `CONFIRMED` | `BooleanField` | Подтвержден ли номер, значения `N` и `Y`, по умолчанию — `N`. Метод `CUser::VerifyPhoneCode` записывает `Y` после верного кода |
| `DATE_SENT` | `DatetimeField` | Дата отправки последнего кода. Метод `CUser::SendPhoneCode` отправляет новый код не раньше чем через 60 секунд после этой даты |

Карта полей не отмечает поля обязательными. Не выводите секрет `OTP_SECRET` пользователю и не передавайте его за пределы сервера. По секрету можно получить код входа.

### Связи {#relations}

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `USER` | [Bitrix\Main\UserTable](../user-table/index.md) | Пользователь с идентификатором из `USER_ID`, соединение `INNER JOIN` |

Класс `UserTable` объявляет обратную связь — поле `PHONE_AUTH`.

**Пример.** Для примера код создает внутри транзакции временного пользователя с номером телефона. Затем код читает номер и состояние подтверждения. В конце код откатывает транзакцию, и пользователь вместе с номером пропадает:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Security\Random;
use Bitrix\Main\UserPhoneAuthTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTransaction();

try
{
    $suffix = Random::getString(8);
    $password = Random::getString(12, true) . 'aA1!';

    $user = new CUser();
    $userId = (int)$user->Add([
        'LOGIN' => 'demo_api_' . $suffix,
        'EMAIL' => 'demo_api_' . $suffix . '@example.ru',
        'PASSWORD' => $password,
        'CONFIRM_PASSWORD' => $password,
        'PHONE_NUMBER' => '+44 20 0000 0000',
    ]);

    if ($userId <= 0)
    {
        echo $user->LAST_ERROR;
        return;
    }

    $phone = UserPhoneAuthTable::getRow([
        'select' => ['PHONE_NUMBER', 'CONFIRMED', 'ATTEMPTS'],
        'filter' => ['=USER_ID' => $userId],
    ]);

    echo implode(' ', $phone);
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `+442000000000 N 0`.

Обработчик `onBeforeAdd` сохранил номер в формате E.164. Номер еще не подтвержден кодом из СМС.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md).

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getByPrimary`, `getRow`, `getRowById`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md). Методы `add` и `update` приводят номер к формату E.164. Подробнее — в разделе [Как класс обрабатывает номер](index.md#phone-processing).

## Смотрите также

- [Parser](../phone-number/parser/index.md)
- [PhoneNumber](../phone-number/phone-number/index.md)
- [UserTable](../user-table/index.md)
