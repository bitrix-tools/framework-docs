---
title: Задать, отключить ли проверку адреса Redirect::setSkipSecurity
description: Метод Redirect::setSkipSecurity задает признак, по которому защита редиректов не проверяет внешний адрес перенаправления. Сам ответ не проверяет адрес.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Redirect::setSkipSecurity` задает, отключить ли проверку адреса перенаправления защитой редиректов. Конструктор вызывает этот метод для второго аргумента.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Redirect`:

```php
public function setSkipSecurity(bool $skipSecurity)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| skipSecurity\* | `bool` | Задает, отключить ли проверку адреса. Если параметр равен `true`, защита редиректов не проверяет адрес |

## Возвращаемое значение

Метод возвращает текущий объект ответа.

## Особенности

- Сам класс `Redirect` не проверяет внешний адрес. Метод `send` передает признак обработчикам события `OnBeforeLocalRedirect` вторым аргументом.
- Обработчик защиты редиректов модуля Проактивная защита учитывает признак. Если признак равен `true`, обработчик не проверяет адрес, и клиент перейдет на внешний адрес. Если признак равен `false` и защита включена, обработчик проверяет внешний адрес по настройкам защиты. Если адрес не прошел проверку, пользователь не попадет на него. Защита показывает страницу предупреждения со статусом `404 Not Found` или перенаправляет на адрес из своих настроек.
- Если модуль Проактивная защита не установлен или защита редиректов выключена, признак ни на что не влияет.
- Защита не проверяет адрес сайта, например `/catalog/`. Адрес с доменом из настроек сайта тоже проходит проверку.
- Функция классического API `LocalRedirect` передает в этот метод свой второй аргумент `$skip_security_check`.

{% note warning "" %}

Отключайте проверку только для адреса, заданного в коде. Не передавайте `true`, если адрес приходит из параметров запроса. Иначе ссылка на ваш сайт сможет перенаправить пользователя на поддельный сайт.

{% endnote %}

## Примеры

**Пример.** Действие перенаправляет на страницу оплаты партнера. Код задает адрес в константе, поэтому отключает проверку:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\Redirect;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoPaymentController extends Controller
{
    private const PAYMENT_URL = 'https://pay.example.ru/checkout/';

    public function configureActions()
    {
        return [
            'pay' => [
                'prefilters' => [],
            ],
        ];
    }

    public function payAction(): Redirect
    {
        return (new Redirect(self::PAYMENT_URL))->setSkipSecurity(true);
    }
}

$response = (new DemoPaymentController())->run('pay', [[]]);

echo $response->getUrl() . PHP_EOL;
var_dump($response->isSkippedSecurity());
```

Код выведет:

```text
https://pay.example.ru/checkout/
bool(true)
```

## Смотрите также

- [Redirect::isSkippedSecurity](is-skipped-security.md)
- [Защита редиректов от фишинга](../../../../../security/proactive-security.md#redirect-protection)
