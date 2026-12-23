---
title: Проверить, можно ли кешировать страницу CacheProvider::isCacheable
description: Метод CacheProvider::isCacheable проверяет, можно ли сохранить текущую страницу в композитный кеш.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheProvider::isCacheable` проверяет, можно ли сохранить текущую страницу в композитный кеш. Метод `Bitrix\Main\Composite\Page::isCacheable` вызывает его, когда ядро заканчивает строить страницу и когда готовится записать копию.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\CacheProvider`:

```php
abstract public function isCacheable();
```

## Возвращаемое значение

Метод возвращает `false`, если кешировать страницу нельзя, и `true`, если можно.

Ядро строго сравнивает результат с `false`. Значения `null`, `0` и пустая строка не запрещают кеширование, поэтому возвращайте значение типа `bool`.

Значение `true` не гарантирует, что страница попадет в кеш. После вызова провайдера метод `Page::isCacheable` проверяет другие условия:

- отладка времени выполнения, запросов SQL и статистики кеша отключена в сессии,
- код ответа — `200` или не задан,
- код страницы не вызвал метод `Page::markNonCacheable`, а шаблоны компонентов не проголосовали против кеширования.

## Особенности

- Если метод вернул `false`, ядро отдает страницу как обычно, без композитного режима.
- Если метод вернул `false` при фоновом AJAX-запросе композитного сайта, ядро удаляет уже сохраненную копию страницы.
- Метод не управляет выдачей готовой копии. Класс `Bitrix\Main\Composite\Responder` отдает ее до подключения ядра и не вызывает провайдер.

## Примеры

**Пример.** Провайдер `DemoSectionCacheProvider` запрещает кешировать страницы раздела `/demo_api/`. Код передает провайдер объекту `Page` и проверяет две страницы:

```php
<?php
use Bitrix\Main\Composite\Data\CacheProvider;
use Bitrix\Main\Composite\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoSectionCacheProvider extends CacheProvider
{
    public function __construct(private readonly string $uri)
    {
    }

    public function isCacheable()
    {
        return !str_starts_with($this->uri, '/demo_api/');
    }

    public function getCachePrivateKey()
    {
        return null;
    }

    public function setUserPrivateKey()
    {
    }

    public function onBeforeEndBufferContent()
    {
    }
}

foreach (['/units/', '/demo_api/units/'] as $uri)
{
    $page = new Page($uri, 'example.ru');
    $page->setCacheProvider(new DemoSectionCacheProvider($uri));

    var_dump($page->isCacheable());
}
```

Код выведет:

```text
bool(true)
bool(false)
```

Код проверяет страницы, но ничего не записывает в кеш.

## Смотрите также

- [Когда ядро вызывает методы провайдера](index.md#lifecycle)
- [CacheProvider::getCachePrivateKey](get-cache-private-key.md)
