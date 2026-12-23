---
title: Получить приватный ключ кеша CacheProvider::getCachePrivateKey
description: Метод CacheProvider::getCachePrivateKey возвращает приватный ключ, по которому композитный сайт хранит отдельную копию страницы для посетителя или группы посетителей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheProvider::getCachePrivateKey` возвращает приватный ключ — строку, которую ядро добавляет к ключу кеша страницы. Композитный сайт хранит копии с разными приватными ключами отдельно, даже если у страниц один адрес.

Метод `Bitrix\Main\Composite\Page::getInstance` вызывает `getCachePrivateKey` один раз, когда создает объект текущей страницы. Метод `Page::getPrivateKey` вызывает его при каждом обращении.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\CacheProvider`:

```php
abstract public function getCachePrivateKey();
```

## Возвращаемое значение

Метод возвращает строку с ключом. Если посетителю подходит общая копия страницы, верните `null`.

## Требования к ключу {#requirements}

- Ключ состоит из латинских букв, цифр, символов `_` и `/`. Остальные символы ядро удаляет, поэтому ключи `user-15` и `user15` указывают на одну копию.
- Ключ не меняется между запросами одного посетителя. Иначе ядро не найдет сохраненную копию и создаст новую.
- Ключ содержит часть, которую нельзя угадать, например хеш с секретной строкой. Посетитель может подставить в cookie любой ключ, и ядро не проверяет, кому он принадлежит.
- Метод [setUserPrivateKey](set-user-private-key.md) сохраняет в cookie то же значение, которое возвращает `getCachePrivateKey`.

Чем меньше разных ключей, тем меньше места занимает кеш. Если содержимое зависит от группы посетителей, а не от каждого посетителя, стройте ключ по группе.

## Примеры

**Пример.** Провайдер `DemoGroupCacheProvider` возвращает ключ группы посетителей. Код строит ключ кеша страницы `/units/` без приватного ключа и с ним:

```php
<?php
use Bitrix\Main\Composite\Data\CacheProvider;
use Bitrix\Main\Composite\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoGroupCacheProvider extends CacheProvider
{
    public function isCacheable()
    {
        return true;
    }

    public function getCachePrivateKey()
    {
        return '/demo_api/group-15';
    }

    public function setUserPrivateKey()
    {
    }

    public function onBeforeEndBufferContent()
    {
    }
}

$provider = new DemoGroupCacheProvider();

echo Page::convertUriToPath('/units/', 'example.ru') . "\n";
echo Page::convertUriToPath('/units/', 'example.ru', $provider->getCachePrivateKey()) . "\n";
```

Код выведет:

```text
/example.ru/units/index@.html
/example.ru/units/index@/demo_api/group15.html
```

Ядро удалило из ключа дефис. Ключ в примере короткий, чтобы показать его место в адресе копии. На сайте добавьте в ключ непредсказуемую часть, как в примере на странице [CacheProvider](index.md).

## Смотрите также

- [CacheProvider::setUserPrivateKey](set-user-private-key.md)
- [AbstractStorage::__construct](../abstract-storage/construct.md)
