---
title: Получить каталог кеша компонента ManagedCache::getCompCachePath
description: Метод ManagedCache::getCompCachePath возвращает каталог кеша компонента — код сайта, путь компонента и соль, которая зависит от страницы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManagedCache::getCompCachePath` возвращает каталог кеша компонента. Класс `CBitrixComponent` передает этот каталог в метод [Cache::startDataCache](../cache/start-data-cache.md), если компонент не задал каталог сам. Аналог в классическом API — метод `$CACHE_MANAGER->GetCompCachePath`.

Сигнатура метода в классе `Bitrix\Main\Data\ManagedCache`:

```php
public function getCompCachePath($relativePath)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| relativePath\* | `string` | Задает путь компонента с косой чертой в начале, например `/bitrix/news.list` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку `/<код сайта><relativePath><соль>`, например `/s1/bitrix/news.list/fbe`. Метод берет код сайта из константы `SITE_ID`.

Соль зависит от того, какая часть страницы выполняется:

- в теле страницы, после подключения `prolog_after.php`, — соль из [Cache::getSalt](../cache/get-salt.md), то есть хеш имени текущего скрипта,
- в прологе, эпилоге и в скриптах без `prolog_after.php` — первые три символа хеша `md5` от кода этапа страницы, например `PB` для `prolog_before.php`.

## Особенности

- Метод не обращается к хранилищу и не создает каталог.
- Константа `SITE_ID` должна быть определена. Ядро определяет ее при подключении `prolog_before.php`.
- Каталог лежит в корневом каталоге обычного кеша `cache`, а не в `managed_cache`.

## Примеры

{% list tabs %}

- D7

  **Пример.** Код получает каталог кеша компонента в скрипте, который подключает только `prolog_before.php`:

  ```php
  <?php
  use Bitrix\Main\Application;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $path = Application::getInstance()->getManagedCache()->getCompCachePath('/bitrix/news.list');

  echo $path === '/' . SITE_ID . '/bitrix/news.list/' . substr(md5('PB'), 0, 3) ? 'match' : 'mismatch';
  ```

  Код выведет `match`.

- Классический API

  **Пример.** Код получает тот же каталог через `$CACHE_MANAGER`:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  global $CACHE_MANAGER;

  echo $CACHE_MANAGER->GetCompCachePath('/bitrix/news.list') === '/' . SITE_ID . '/bitrix/news.list/' . substr(md5('PB'), 0, 3) ? 'match' : 'mismatch';
  ```

  Код выведет `match`.

{% endlist %}

## Смотрите также

- [Cache::getSalt](../cache/get-salt.md)
- [Cache::startDataCache](../cache/start-data-cache.md)
