---
title: Сохранить приватный ключ в cookie CacheProvider::setUserPrivateKey
description: Метод CacheProvider::setUserPrivateKey сохраняет приватный ключ композитного кеша в cookie посетителя, чтобы при следующем запросе композитный сайт нашел копию страницы этого посетителя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheProvider::setUserPrivateKey` сохраняет приватный ключ в cookie посетителя. При следующем запросе композитный сайт читает cookie до подключения ядра и по ключу находит копию страницы этого посетителя.

Метод `Bitrix\Main\Composite\Page::setUserPrivateKey` вызывает его в двух случаях:

- ядро записало новую копию страницы,
- ядро ставит cookie `CC` авторизованному пользователю, для групп которого включен композитный режим, например после входа на сайт.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\CacheProvider`:

```php
abstract public function setUserPrivateKey();
```

## Возвращаемое значение

Ядро не использует результат метода.

## Что должна сделать реализация {#contract}

Передайте ключ и срок жизни cookie в метод `Bitrix\Main\Composite\Helper::setUserPrivateKey`. Он берет имя cookie из ключа `COOKIE_PK` настроек композитного сайта. По умолчанию имя — `BITRIX_SM_PK`. JavaScript не может прочитать эту cookie, потому что метод ставит ей признак `HttpOnly`.

- Передавайте то же значение, которое возвращает [getCachePrivateKey](get-cache-private-key.md). Иначе композитный сайт будет искать копию по другому ключу.
- Если `getCachePrivateKey` вернул `null`, не сохраняйте cookie. Без нее композитный сайт отдает общую копию страницы.
- Второй параметр `Helper::setUserPrivateKey` задает время окончания в секундах Unix. Если его не передать, браузер удалит cookie после закрытия.

Когда пользователь выходит с сайта, ядро удаляет cookie само.

## Примеры

**Пример.** Провайдер `DemoCookieCacheProvider` сохраняет ключ в cookie на сутки. Код передает провайдер объекту `Page`, вызывает метод и проверяет, есть ли в ответе заголовок с ключом:

```php
<?php
use Bitrix\Main\Composite\Data\CacheProvider;
use Bitrix\Main\Composite\Helper;
use Bitrix\Main\Composite\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoCookieCacheProvider extends CacheProvider
{
    public function isCacheable()
    {
        return true;
    }

    public function getCachePrivateKey()
    {
        return '/demo_api/' . md5(\CMain::GetServerUniqID() . 'demo_api');
    }

    public function setUserPrivateKey()
    {
        Helper::setUserPrivateKey($this->getCachePrivateKey(), time() + 86400);
    }

    public function onBeforeEndBufferContent()
    {
    }
}

$provider = new DemoCookieCacheProvider();

$page = new Page('/units/', 'example.ru');
$page->setCacheProvider($provider);
$page->setUserPrivateKey();

$cookies = array_filter(
    headers_list(),
    static fn($header) => str_contains($header, rawurlencode($provider->getCachePrivateKey()))
);

// Удаляем cookie примера до вывода, чтобы она не осталась в браузере
Helper::deleteUserPrivateKey();

echo count($cookies);
```

Код выведет `1`, если открыть скрипт в браузере. В консоли PHP не формирует заголовки ответа, поэтому код выведет `0`.

Пример заменяет и удаляет cookie с приватным ключом. Если на сайте уже работает другой провайдер, запускайте пример на тестовом сайте.

## Смотрите также

- [CacheProvider::getCachePrivateKey](get-cache-private-key.md)
- [Композитный сайт](../../../../../performance/composite-site.md)
