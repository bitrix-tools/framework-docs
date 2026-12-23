---
title: Подготовить страницу перед записью в кеш CacheProvider::onBeforeEndBufferContent
description: Метод CacheProvider::onBeforeEndBufferContent выполняет код провайдера в конце построения страницы, до проверки и записи композитной копии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheProvider::onBeforeEndBufferContent` выполняет код провайдера, когда ядро построило страницу, но еще не вывело ее и не записало копию. В нем можно добавить на страницу строку, скрипт или стиль методами класса [Asset](../../../page/asset/index.md).

Регистрировать метод как обработчик события не нужно. Ядро само вызывает его у провайдера через `Bitrix\Main\Composite\Page::onBeforeEndBufferContent`, когда обрабатывает событие `OnBeforeEndBufferContent` модуля `main` в композитном режиме.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\CacheProvider`:

```php
abstract public function onBeforeEndBufferContent();
```

## Возвращаемое значение

Ядро не использует результат метода. Если готовить страницу не нужно, оставьте тело метода пустым.

## Особенности

- Ядро вызывает метод до [isCacheable](is-cacheable.md), поэтому он работает и на страницах, которые провайдер запретит кешировать.
- Строка, которую добавил метод, попадает в копию страницы. Копию без приватного ключа видят все посетители. Не добавляйте в нее данные одного посетителя.

## Примеры

**Пример.** Провайдер `DemoMetaCacheProvider` добавляет в заголовок страницы метатег. Код вызывает метод через объект `Page` так же, как ядро, и проверяет, что метатег попал в набор строк страницы:

```php
<?php
use Bitrix\Main\Composite\Data\CacheProvider;
use Bitrix\Main\Composite\Page;
use Bitrix\Main\Page\Asset;
use Bitrix\Main\Page\AssetLocation;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMetaCacheProvider extends CacheProvider
{
    public function isCacheable()
    {
        return true;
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
        Asset::getInstance()->addString(
            '<meta name="demo_api" content="units">',
            false,
            AssetLocation::AFTER_CSS
        );
    }
}

$page = new Page('/units/', 'example.ru');
$page->setCacheProvider(new DemoMetaCacheProvider());
$page->onBeforeEndBufferContent();

$strings = Asset::getInstance()->getStrings(AssetLocation::AFTER_CSS);

var_dump(str_contains($strings, '<meta name="demo_api" content="units">'));
```

Код выведет `bool(true)`.

## Смотрите также

- [Asset::addString](../../../page/asset/add-string.md)
- [Когда ядро вызывает методы провайдера](index.md#lifecycle)
