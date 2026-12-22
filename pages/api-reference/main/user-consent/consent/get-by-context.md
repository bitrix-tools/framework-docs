---
title: Получить запись согласия Consent::getByContext
description: Метод Consent::getByContext возвращает первую запись согласия пользователя по соглашению и источнику или null, если соглашения нет, оно неактивно или согласие не найдено.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает запись согласия, которое пользователь уже дал. Вызывайте его, чтобы не показывать запрос согласия повторно.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Consent`:

```php
public static function getByContext($agreementId, $originatorId = null, $originId = null, $params = Array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| agreementId\* | `int` | Идентификатор соглашения |
| originatorId | `string` | Код `CODE` источника из обработчика события `OnUserConsentProviderList`. Учитывается только вместе с `originId`. По умолчанию — `null` |
| originId | `string` или `int` | Идентификатор объекта в источнике, например формы. Учитывается только вместе с `originatorId`. По умолчанию — `null` |
| params | `array` | Дополнительные данные. По умолчанию — пустой массив |

Метод учитывает ключ `USER_ID` массива `params` — идентификатор пользователя, чье согласие нужно найти.

## Возвращаемое значение

Метод возвращает первую запись выборки в виде массива или `null`. Массив содержит поля записи согласия:

#|
|| Ключ | Тип | Описание ||
|| `ID` | `int` | Идентификатор записи согласия ||
|| `DATE_INSERT` | `\Bitrix\Main\Type\DateTime` | Дата и время записи согласия ||
|| `AGREEMENT_ID` | `int` | Идентификатор соглашения ||
|| `USER_ID` | `int` | Идентификатор пользователя, который дал согласие. Для неавторизованного посетителя значение `null` ||
|| `IP` | `string` | IP-адрес пользователя ||
|| `URL` | `string` | Адрес страницы, на которой получено согласие ||
|| `ORIGINATOR_ID` | `string` или `null` | Код источника ||
|| `ORIGIN_ID` | `string` или `null` | Идентификатор объекта в источнике ||
|#

Значение `null` метод возвращает, если соглашения с переданным идентификатором нет, соглашение неактивно или подходящей записи в выборке нет. Пункты согласия в запись не входят: они хранятся отдельно, в таблице `Internals\UserConsentItemTable`. Метод [getItems](get-items.md) переводит значения пунктов в тексты.

## Особенности

Пользователя метод определяет так же, как [addByContext](add-by-context.md): берет ключ `USER_ID` массива `params`, только если значение больше нуля, иначе берет текущего авторизованного пользователя. Если пользователь неизвестен, условия по пользователю в выборке нет, и метод находит согласие любого пользователя с этим соглашением и источником.

Условие по источнику метод добавляет, только если переданы оба аргумента: `originatorId` и `originId`. С непустым `originId` и пустым `originatorId` метод ищет согласие без учета источника.

Метод возвращает первую запись выборки, порядок записей метод не задает. Если у пользователя несколько подходящих согласий, какая запись попадет в результат, зависит от базы данных.

## Примеры

**Пример.** Код записывает согласие пользователя с идентификатором `1`, затем ищет его для этого пользователя, для другого пользователя и без указания пользователя:

```php
<?php
use Bitrix\Main\UserConsent\Consent;
use Bitrix\Main\UserConsent\Internals\AgreementTable;
use Bitrix\Main\UserConsent\Internals\ConsentTable;
use Bitrix\Main\UserConsent\Internals\UserConsentItemTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreementId = null;
$consentId = null;

try
{
    $addResult = AgreementTable::add([
        'NAME' => 'demo_agreement',
        'TYPE' => 'C',
        'ACTIVE' => 'Y',
        'AGREEMENT_TEXT' => 'Согласие на обработку персональных данных.',
        'LABEL_TEXT' => 'Я принимаю условия соглашения',
    ]);
    if (!$addResult->isSuccess())
    {
        throw new RuntimeException('Соглашение не создано');
    }

    $agreementId = $addResult->getId();
    $consentId = Consent::addByContext($agreementId, 'demo/source', 1, [
        'USER_ID' => 1,
        'IP' => '127.0.0.1',
        'URL' => 'https://example.ru/form/',
    ]);

    $consent = Consent::getByContext($agreementId, 'demo/source', 1, ['USER_ID' => 1]);
    echo 'согласие найдено: ', $consent === null ? 'нет' : 'да', "\n";
    echo 'источник в записи: ', $consent['ORIGINATOR_ID'] ?? '', "\n";

    $otherConsent = Consent::getByContext($agreementId, 'demo/source', 1, ['USER_ID' => 2]);
    echo 'согласие другого пользователя: ', $otherConsent === null ? 'не найдено' : 'найдено', "\n";

    $anyConsent = Consent::getByContext($agreementId, 'demo/source', 1);
    echo 'без пользователя согласие найдено: ', $anyConsent === null ? 'нет' : 'да', "\n";
}
finally
{
    if ($consentId !== null)
    {
        UserConsentItemTable::removeItems($consentId);
        ConsentTable::delete($consentId);
    }

    if ($agreementId !== null)
    {
        AgreementTable::delete($agreementId);
    }
}
```

Код выведет:

```text
согласие найдено: да
источник в записи: demo/source
согласие другого пользователя: не найдено
без пользователя согласие найдено: да
```

## Смотрите также

- [Consent::addByContext](add-by-context.md)
- [Consent::getOriginData](get-origin-data.md)
- [Agreement::isActive](../agreement/is-active.md)
