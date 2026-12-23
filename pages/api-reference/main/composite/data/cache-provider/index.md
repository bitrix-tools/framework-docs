---
title: CacheProvider — провайдер композитного кеша
description: 'Абстрактный класс Bitrix\Main\Composite\Data\CacheProvider описывает провайдер, который запрещает кешировать страницу и разделяет копии страниц по посетителям. Обработчик события OnGetStaticCacheProvider возвращает объект провайдера.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Composite\Data`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `CacheProvider` описывает провайдер — объект, который меняет правила композитного кеша без правки ядра. По умолчанию композитный сайт хранит одну копию страницы для всех посетителей. Провайдер нужен в двух случаях:

- у посетителей или групп посетителей должны быть свои копии страниц, потому что статическая часть у них разная,
- решение о кешировании зависит от условия, которого нет в настройках композитного сайта.

В модуле `main` нет готового провайдера. Модуль `intranet` объявляет свой провайдер, который хранит отдельную копию для каждого авторизованного пользователя.

Подробнее о технологии — в статье [Композитный сайт](../../../../../performance/composite-site.md).

## Методы класса {#methods}

Все методы абстрактные. Наследник реализует каждый из них.

| Метод | Описание | С версии |
| --- | --- | --- |
| [isCacheable](is-cacheable.md) | Проверяет, можно ли кешировать страницу | |
| [getCachePrivateKey](get-cache-private-key.md) | Возвращает приватный ключ, который отделяет копию посетителя | |
| [setUserPrivateKey](set-user-private-key.md) | Сохраняет приватный ключ в cookie посетителя | |
| [onBeforeEndBufferContent](on-before-end-buffer-content.md) | Подготавливает страницу перед записью в кеш | |

## Как подключить провайдер {#extend}

1. Объявите класс, который наследует `CacheProvider`, и реализуйте четыре метода.
2. Добавьте обработчик события `OnGetStaticCacheProvider` модуля `main`. Обработчик не получает параметров и возвращает объект провайдера.
3. Зарегистрируйте обработчик в файле `init.php` методом [addEventHandlerCompatible](../../../event-manager/add-event-handler-compatible.md) или при установке модуля методом [registerEventHandlerCompatible](../../../event-manager/register-event-handler-compatible.md).

Ядро вызывает обработчики по порядку сортировки и берет первый объект, который наследует `CacheProvider`. После этого ядро не вызывает остальные обработчики. Если обработчик вернул другое значение, например `null`, ядро переходит к следующему. Так обработчик может отказаться от провайдера для текущего запроса.

За один запрос ядро может вызвать обработчик несколько раз, и каждый вызов может вернуть новый объект. Не храните в свойствах провайдера данные, которые нужны между вызовами.

## Когда ядро вызывает методы {#lifecycle}

Ядро работает с провайдером через класс `Bitrix\Main\Composite\Page`.

| Этап | Метод |
| --- | --- |
| Ядро впервые за запрос получает объект текущей страницы методом `Page::getInstance` | [getCachePrivateKey](get-cache-private-key.md) |
| Ядро заканчивает строить страницу в композитном режиме | [onBeforeEndBufferContent](on-before-end-buffer-content.md), затем [isCacheable](is-cacheable.md) |
| Ядро готовится записать копию | [isCacheable](is-cacheable.md) |
| Ядро записало копию | [setUserPrivateKey](set-user-private-key.md) |
| Пользователь из групп композитного сайта авторизовался | [getCachePrivateKey](get-cache-private-key.md), затем [setUserPrivateKey](set-user-private-key.md) |

Класс `Bitrix\Main\Composite\Responder` отдает посетителю готовую копию. Он работает до подключения ядра и не вызывает провайдер. Класс берет приватный ключ из cookie посетителя.

{% note warning "" %}

Ядро не проверяет, кому принадлежит ключ из cookie. Если посетитель подставит ключ другого посетителя, он получит копию страницы, которую ядро сохранило для этого ключа. Добавляйте в ключ часть, которую нельзя угадать, и не помещайте в статическую часть страницы конфиденциальные данные.

{% endnote %}

## Примеры

**Пример.** Провайдер `DemoUserCacheProvider` хранит отдельную копию страниц для каждого пользователя. Ключ содержит идентификатор пользователя и хеш с уникальной строкой сайта. Код добавляет обработчик, получает ключ через класс `Page` и удаляет обработчик в блоке `finally`:

```php
<?php
use Bitrix\Main\Composite\Data\CacheProvider;
use Bitrix\Main\Composite\Helper;
use Bitrix\Main\Composite\Page;
use Bitrix\Main\EventManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUserCacheProvider extends CacheProvider
{
    public function __construct(private readonly int $userId)
    {
    }

    public function isCacheable()
    {
        return $this->userId > 0;
    }

    public function getCachePrivateKey()
    {
        if ($this->userId <= 0)
        {
            return null;
        }

        return '/demo_api/' . $this->userId . '/' . md5(\CMain::GetServerUniqID() . $this->userId);
    }

    public function setUserPrivateKey()
    {
        $privateKey = $this->getCachePrivateKey();
        if ($privateKey !== null)
        {
            Helper::setUserPrivateKey($privateKey, time() + 86400);
        }
    }

    public function onBeforeEndBufferContent()
    {
    }
}

$eventManager = EventManager::getInstance();
$handlerKey = $eventManager->addEventHandlerCompatible(
    'main',
    'OnGetStaticCacheProvider',
    // На сайте возьмите идентификатор текущего пользователя
    static fn() => new DemoUserCacheProvider(15),
    false,
    1
);

try
{
    $privateKey = Page::getPrivateKey();

    echo dirname($privateKey) . "\n";
    echo strlen(basename($privateKey)) . "\n";
}
finally
{
    $eventManager->removeEventHandler('main', 'OnGetStaticCacheProvider', $handlerKey);
}
```

Код выведет:

```text
/demo_api/15
32
```

Сортировка `1` ставит обработчик раньше других, чтобы ядро взяло провайдер из примера.

## Смотрите также

- [AbstractStorage](../abstract-storage/index.md)
- [EventManager::addEventHandlerCompatible](../../../event-manager/add-event-handler-compatible.md)
- [Композитный сайт](../../../../../performance/composite-site.md)
