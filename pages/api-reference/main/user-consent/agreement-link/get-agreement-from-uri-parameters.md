---
title: Восстановить соглашение по параметрам ссылки AgreementLink::getAgreementFromUriParameters
description: Метод AgreementLink::getAgreementFromUriParameters проверяет подпись параметров ссылки и возвращает объект Agreement или null, а причину отказа записывает в getErrors.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод восстанавливает соглашение по параметрам адреса, которые построил [getUri](get-uri.md). Он проверяет подпись данных, разбирает их и загружает соглашение. Если проверка не прошла, метод возвращает `null`, а причину записывает в [getErrors](get-errors.md).

Сигнатура метода в классе `Bitrix\Main\UserConsent\AgreementLink`:

```php
public static function getAgreementFromUriParameters(array $parameters = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameters | `array` | Параметры адреса с ключами `data` и `sec`. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает объект [Agreement](../agreement/index.md) или `null`. Объект метод возвращает, если подпись верна, данные разобраны, а соглашение существует и активно.

## Коды ошибок {#error-codes}

Причину отказа метод записывает в список ошибок. Код ошибки берется у объекта `\Bitrix\Main\Error` методом `getCode`.

| Код | Когда возникает |
| --- | --- |
| 1 | В параметрах нет ключа `data` или `sec`, значение пустое или не строка |
| 2 | После декодирования из `base64` значение `data` или `sec` пустое |
| 3 | Подпись данных не совпадает: данные изменили после подписания |
| 4 | Соглашения с идентификатором из данных нет |
| 5 | Соглашение есть, но неактивно |
| 6 | Данные не разбираются как JSON, либо ключа `id` или `replace` нет или его значение — `null` |
| 7 | Проверка подписи завершилась исключением |

## Особенности

Метод читает ключи `data` и `sec` напрямую, без проверки на существование: если ключа в массиве нет, значение равно `null`, и метод добавляет ошибку 1.

Порядок проверок фиксирован: сначала ключи, затем декодирование `base64`, затем подпись, затем разбор JSON, затем существование и активность соглашения. Метод останавливается на первой неудачной проверке и добавляет одну ошибку.

Подпись метод проверяет классом `Signer` с солью `user_consent`. Исключение при проверке подписи метод перехватывает и записывает ошибкой 7 с текстом исключения.

Данные из ссылки метод передает конструктору `Agreement` как значения подстановки. Текст соглашения метод не читает: его возвращает [Agreement::getText](../agreement/get-text.md).

## Примеры

**Пример.** Код строит ссылку на активное соглашение, восстанавливает соглашение по ее параметрам, а затем проверяет подделку данных и остальные отказы:

```php
<?php
use Bitrix\Main\UserConsent\AgreementLink;
use Bitrix\Main\UserConsent\Internals\AgreementTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreementIds = [];

try
{
    $activeResult = AgreementTable::add([
        'NAME' => 'demo_agreement',
        'TYPE' => 'C',
        'ACTIVE' => 'Y',
        'AGREEMENT_TEXT' => 'Текст соглашения.',
        'LABEL_TEXT' => 'Я принимаю',
    ]);
    $inactiveResult = AgreementTable::add([
        'NAME' => 'demo_inactive',
        'TYPE' => 'C',
        'ACTIVE' => 'N',
        'AGREEMENT_TEXT' => 'Текст соглашения.',
        'LABEL_TEXT' => 'Я принимаю',
    ]);
    if (!$activeResult->isSuccess() || !$inactiveResult->isSuccess())
    {
        throw new RuntimeException('Соглашения не созданы');
    }

    $agreementIds = [$activeResult->getId(), $inactiveResult->getId()];

    $uri = AgreementLink::getUri($agreementIds[0], ['company' => 'Demo'], 'https://example.ru/agreement/');
    parse_str(parse_url($uri, PHP_URL_QUERY), $parameters);

    $agreement = AgreementLink::getAgreementFromUriParameters($parameters);
    echo 'соглашение восстановлено: ', $agreement === null ? 'нет' : 'да', "\n";
    echo 'заголовок: ', $agreement === null ? '' : $agreement->getTitle(), "\n";

    $data = json_decode(base64_decode($parameters['data']), true);
    $data['replace'] = ['company' => 'Forged'];
    $forgedParameters = $parameters;
    $forgedParameters['data'] = base64_encode(json_encode($data));
    AgreementLink::getAgreementFromUriParameters($forgedParameters);
    echo 'подделка данных: код ', AgreementLink::getErrors()[0]->getCode(), "\n";

    $inactiveUri = AgreementLink::getUri($agreementIds[1], [], 'https://example.ru/agreement/');
    parse_str(parse_url($inactiveUri, PHP_URL_QUERY), $inactiveParameters);
    AgreementLink::getAgreementFromUriParameters($inactiveParameters);
    echo 'неактивное соглашение: код ', AgreementLink::getErrors()[0]->getCode(), "\n";

    AgreementLink::getAgreementFromUriParameters(['data' => '!!!', 'sec' => '!!!']);
    echo 'битые параметры: код ', AgreementLink::getErrors()[0]->getCode(), "\n";

    AgreementLink::getAgreementFromUriParameters([]);
    echo 'без параметров: код ', AgreementLink::getErrors()[0]->getCode(), "\n";

    $zeroUri = AgreementLink::getUri(0, [], 'https://example.ru/agreement/');
    parse_str(parse_url($zeroUri, PHP_URL_QUERY), $zeroParameters);
    AgreementLink::getAgreementFromUriParameters($zeroParameters);
    echo 'несуществующее соглашение: код ', AgreementLink::getErrors()[0]->getCode(), "\n";
}
finally
{
    foreach ($agreementIds as $agreementId)
    {
        AgreementTable::delete($agreementId);
    }
}
```

Код выведет:

```text
соглашение восстановлено: да
заголовок: Текст соглашения
подделка данных: код 3
неактивное соглашение: код 5
битые параметры: код 2
без параметров: код 1
несуществующее соглашение: код 6
```

## Смотрите также

- [AgreementLink::getUri](get-uri.md)
- [AgreementLink::getErrors](get-errors.md)
- [Agreement::getText](../agreement/get-text.md)
