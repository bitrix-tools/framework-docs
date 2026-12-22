---
title: Построить ссылку на текст соглашения AgreementLink::getUri
description: Метод AgreementLink::getUri добавляет к адресу параметры data с идентификатором соглашения и значениями подстановки и sec с подписью этих данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод строит адрес страницы с текстом соглашения. В адрес он добавляет два параметра: `data` с идентификатором соглашения и значениями подстановки и `sec` с подписью этих данных. Компонент `bitrix:main.userconsent.view` восстанавливает соглашение по этим параметрам методом [getAgreementFromUriParameters](get-agreement-from-uri-parameters.md).

Сигнатура метода в классе `Bitrix\Main\UserConsent\AgreementLink`:

```php
public static function getUri($agreementId, array $replace = [], $baseUri = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| agreementId\* | `int` | Идентификатор соглашения |
| replace | `array` | Значения для подстановки в стандартный текст и подпись. В текст собственного соглашения не подставляются. По умолчанию — пустой массив |
| baseUri | `string` | Базовый адрес страницы с текстом соглашения. По умолчанию — пустая строка |

## Возвращаемое значение

Метод возвращает строку — адрес страницы с параметрами `data` и `sec`. Параметр `data` содержит `base64` от JSON с ключами `id` — идентификатор соглашения и `replace` — значения подстановки. Параметр `sec` содержит `base64` от подписи данных с солью `user_consent`.

## Особенности

Метод не проверяет, что соглашение с переданным идентификатором существует. Если соглашения нет, конструктор `Agreement` его не загружает, идентификатор в объекте остается пустым, и в данных ссылки ключ `id` получает значение `null`. Разбор такой ссылки завершается ошибкой 6.

Значения подстановки попадают в ссылку открытым текстом: `base64` кодирует данные, но не шифрует их. Любой, кто получил ссылку, прочитает значения. Не передавайте в `replace` секретные данные.

Подпись привязана к ключу подписи установки: класс `Signer` берет его из параметра `signer_default_key` модуля `main` и дополняет ключом `crypto_key` из раздела `crypto` настроек ядра. На другой установке с другим ключом ссылка проверку не пройдет. Сохранять и переносить ссылку между установками нельзя, стройте ее заново.

Базовый адрес метод разбирает классом `Uri` и добавляет параметры к его строке запроса. Если в `baseUri` уже есть параметры, метод сохраняет их и дополняет новыми. Параметры `data` и `sec` из `baseUri` заменяются, якорь после `#` отбрасывается.

## Примеры

**Пример.** Код создает собственное соглашение, строит ссылку и выводит разобранные данные, а затем строит ссылку для несуществующего соглашения:

```php
<?php
use Bitrix\Main\UserConsent\AgreementLink;
use Bitrix\Main\UserConsent\Internals\AgreementTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreementId = null;

try
{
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

    $uri = AgreementLink::getUri($agreementId, ['company' => 'Demo'], 'https://example.ru/agreement/');
    parse_str(parse_url($uri, PHP_URL_QUERY), $parameters);
    $data = json_decode(base64_decode($parameters['data']), true);

    echo 'значения подстановки: ', json_encode($data['replace'], JSON_UNESCAPED_UNICODE), "\n";
    echo 'идентификатор в данных есть: ', $data['id'] ? 'да' : 'нет', "\n";
    echo 'подпись в ссылке есть: ', $parameters['sec'] ? 'да' : 'нет', "\n";

    $zeroUri = AgreementLink::getUri(0, [], 'https://example.ru/agreement/');
    parse_str(parse_url($zeroUri, PHP_URL_QUERY), $zeroParameters);
    $zeroData = json_decode(base64_decode($zeroParameters['data']), true);
    echo 'без соглашения идентификатор пуст: ', $zeroData['id'] === null ? 'да' : 'нет', "\n";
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
значения подстановки: {"company":"Demo"}
идентификатор в данных есть: да
подпись в ссылке есть: да
без соглашения идентификатор пуст: да
```

## Смотрите также

- [AgreementLink::getAgreementFromUriParameters](get-agreement-from-uri-parameters.md)
- [AgreementLink::getErrors](get-errors.md)
- [Signer](../../security/sign/signer/index.md)
