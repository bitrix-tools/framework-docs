---
title: Redirect — ответ-перенаправление
description: Класс Bitrix\Main\Engine\Response\Redirect перенаправляет клиента на другой адрес со статусом 302. При отправке дополняет адрес сайта доменом и передает внешний адрес на проверку защите редиректов.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Redirect` — HTTP-ответ, который перенаправляет клиента на другой адрес. Действие контроллера возвращает объект `Redirect`, и ядро отправляет заголовок `Location` вместо JSON. Ответ по умолчанию получает статус `302 Found`. Метод [setStatus](../../../http-response/set-status.md) задает другой статус.

Обычно объект создают не конструктором, а методом [Controller::redirectTo](../../controller/redirect-to.md) или [HttpResponse::redirectTo](../../../http-response/redirect-to.md). Эти методы создают ответ с проверкой внешних адресов. Функция классического API `LocalRedirect` тоже создает объект `Redirect` и сразу отправляет его.

Защита редиректов модуля Проактивная защита проверяет внешний адрес, если она включена. Метод [setSkipSecurity](set-skip-security.md) отключает эту проверку для одного ответа.

Подробнее — в разделе [Перенаправление](../../../../../framework/request-response.md#redirect) статьи «Request и Response».

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getUrl](get-url.md) | Возвращает адрес перенаправления | |
| [setUrl](set-url.md) | Задает адрес перенаправления | |
| [isSkippedSecurity](is-skipped-security.md) | Проверяет, отключена ли проверка внешнего адреса | |
| [setSkipSecurity](set-skip-security.md) | Задает, отключить ли проверку внешнего адреса | |

## Как метод send строит заголовок Location {#send}

Метод `send` не меняет адрес объекта. Он вычисляет значение заголовка `Location` по шагам:

1. Если сайт работает на пробной версии с истекшим сроком, метод выводит сообщение об окончании пробного периода и завершает скрипт.
2. Если адрес без схемы не начинается с `/`, метод дополняет его каталогом текущей страницы. Во внешнем адресе метод приводит к единому виду часть с именем пользователя и паролем. Для этого метод использует класс [Uri](../../../web/uri/index.md).
3. Метод удаляет из адреса переводы строк и заменяет `&amp;` на `&`. Так заголовок `Location` не разделится на несколько заголовков.
4. Метод вызывает обработчики события `OnBeforeLocalRedirect` модуля `main`. Обработчик получает адрес, признак из [isSkippedSecurity](is-skipped-security.md), признак внешнего адреса и сам объект ответа. Обработчик может изменить адрес и признак внешнего адреса.
5. Для адреса сайта метод добавляет схему, домен и порт текущего запроса. Перед этим метод сохраняет cookie для передачи на другие домены сайта.
6. Метод добавляет заголовок `Location`, вызывает обработчики события `OnLocalRedirect` и отправляет ответ.

Метод считает внешним адрес, который начинается с `http://`, `https://` или `ftp://` в любом регистре. Остальные адреса метод считает адресами сайта.

Примеры для запроса, который пришел на `https://example.ru/`:

| Адрес в объекте | Заголовок `Location` |
| --- | --- |
| `/units/` | `https://example.ru/units/` |
| `page.php?a=1&amp;b=2`, текущий каталог `/catalog/` | `https://example.ru/catalog/page.php?a=1&b=2` |
| `?page=2`, текущий каталог `/catalog/` | `https://example.ru/catalog/?page=2` |
| `//example.ru/units/` | `https://example.ru//example.ru/units/` |
| `https://partner.example.ru/` | `https://partner.example.ru/`, если адрес прошел проверку защиты редиректов |

Модуль Проактивная защита реализует защиту редиректов в обработчике события `OnBeforeLocalRedirect`. Если адрес не прошел проверку, пользователь не попадет на него. Обработчик показывает страницу предупреждения со статусом `404 Not Found` или перенаправляет на адрес из настроек защиты — в зависимости от настройки действия. По умолчанию защита показывает страницу предупреждения. Подробнее — в разделе [Защита редиректов от фишинга](../../../../../security/proactive-security.md#redirect-protection).

## Наследование {#inheritance}

Класс наследует [HttpResponse](../../../http-response/index.md), а тот — абстрактный класс `Bitrix\Main\Response`.

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `__construct($url, bool $skipSecurity = false)` | Задает статус `302 Found`, адрес и признак [setSkipSecurity](set-skip-security.md). По умолчанию проверка внешнего адреса включена |
| `send()` | Строит заголовок `Location` из адреса объекта и отправляет ответ. Записывает время перенаправления в сессию, в ключ `BX_REDIRECT_TIME`. Подробнее — в разделе [Как метод send строит заголовок Location](#send) |

### Унаследованные методы {#inherited-methods}

Методы заголовков, cookie и статуса класс получает от [HttpResponse](../../../http-response/index.md#methods).

Методы `setContent`, `appendContent`, `getContent` и `clear` работают как в классе `Bitrix\Main\Response`. Они перечислены на странице [HttpResponse](../../../http-response/index.md#inherited-methods).

## Примеры

**Пример.** Действие контроллера перенаправляет на страницу каталога со статусом 301. Код запускает действие из консоли и выводит класс, статус и адрес ответа:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\Redirect;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoCatalogController extends Controller
{
    public function configureActions()
    {
        return [
            'open' => [
                'prefilters' => [],
            ],
        ];
    }

    public function openAction(): Redirect
    {
        $response = new Redirect('/catalog/');
        $response->setStatus('301 Moved Permanently');

        return $response;
    }
}

$response = (new DemoCatalogController())->run('open', [[]]);

echo get_class($response) . ' ' . $response->getStatus() . ' ' . $response->getUrl();
```

Код выведет `Bitrix\Main\Engine\Response\Redirect 301 /catalog/`.

## Смотрите также

- [HttpResponse](../../../http-response/index.md)
- [Controller::redirectTo](../../controller/redirect-to.md)
- [HttpResponse::redirectTo](../../../http-response/redirect-to.md)
- [Request и Response](../../../../../framework/request-response.md#redirect)
- [Защита редиректов от фишинга](../../../../../security/proactive-security.md#redirect-protection)
