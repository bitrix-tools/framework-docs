---
title: Получить ошибки разбора ссылки AgreementLink::getErrors
description: Метод AgreementLink::getErrors возвращает список ошибок разбора параметров ссылки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает ошибки, которые записал метод [getAgreementFromUriParameters](get-agreement-from-uri-parameters.md). Коды ошибок разбора описаны в таблице на странице [getAgreementFromUriParameters](get-agreement-from-uri-parameters.md#error-codes).

Сигнатура метода в классе `Bitrix\Main\UserConsent\AgreementLink`:

```php
public static function getErrors()
```

## Возвращаемое значение

Метод возвращает массив объектов `\Bitrix\Main\Error`. Пустой массив означает, что ошибок нет. У каждого объекта методы `getCode` и `getMessage` возвращают код и текст ошибки.

## Особенности

Список ошибок хранится в статическом свойстве класса, поэтому он общий для всех объектов `AgreementLink` в одном запросе.

Оба метода очищают список в начале вызова: [getUri](get-uri.md) и [getAgreementFromUriParameters](get-agreement-from-uri-parameters.md). Ошибки предыдущего вызова поэтому не попадают в результат следующего. Читать список нужно сразу после вызова метода, который их записал.

[getUri](get-uri.md) ошибок в список не добавляет: метод строит ссылку и очищает список. Ошибки появляются только при разборе параметров.

## Примеры

**Пример.** Код вызывает разбор без параметров, читает ошибку, а затем строит ссылку и показывает, что список очистился:

```php
<?php
use Bitrix\Main\UserConsent\AgreementLink;
use Bitrix\Main\UserConsent\Internals\AgreementTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreementId = null;

try
{
    AgreementLink::getAgreementFromUriParameters([]);
    $errors = AgreementLink::getErrors();
    echo 'ошибок после разбора без параметров: ', count($errors), "\n";
    echo 'код: ', $errors[0]->getCode(), "\n";
    echo 'текст: ', $errors[0]->getMessage(), "\n";

    $addResult = AgreementTable::add([
        'NAME' => 'demo_agreement',
        'TYPE' => 'C',
        'ACTIVE' => 'Y',
        'AGREEMENT_TEXT' => 'Текст соглашения.',
        'LABEL_TEXT' => 'Я принимаю',
    ]);
    if (!$addResult->isSuccess())
    {
        throw new RuntimeException('Соглашение не создано');
    }

    $agreementId = $addResult->getId();
    AgreementLink::getUri($agreementId, [], 'https://example.ru/agreement/');
    echo 'ошибок после построения ссылки: ', count(AgreementLink::getErrors()), "\n";
}
finally
{
    if ($agreementId !== null)
    {
        AgreementTable::delete($agreementId);
    }
}
```

Код выведет:

```text
ошибок после разбора без параметров: 1
код: 1
текст: Parameters not found
ошибок после построения ссылки: 0
```

## Смотрите также

- [AgreementLink::getAgreementFromUriParameters](get-agreement-from-uri-parameters.md)
- [AgreementLink::getUri](get-uri.md)
- [Error](../../error/index.md)
