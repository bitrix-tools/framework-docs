---
title: Получить адрес рамки проигрывателя UrlPreview::getInnerFrameUrl
description: Метод UrlPreview::getInnerFrameUrl возвращает адрес страницы компонента предпросмотра с идентификатором метаданных и именем провайдера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::getInnerFrameUrl` возвращает адрес внутренней страницы компонента `bitrix:main.urlpreview`. Эту страницу подставляют в атрибут `src` рамки проигрывателя.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function getInnerFrameUrl($id, $provider = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Идентификатор записи метаданных |
| provider | `string` | Имя провайдера видео. По умолчанию — пустая строка |

## Возвращаемое значение

Адрес страницы `frame.php` компонента с параметрами `id` и `provider` или `false`, если шаблон пути компонента не удалось построить.

## Особенности

Путь к компоненту метод получает через `CComponentEngine::makeComponentPath` и `getLocalPath`. Поэтому адрес учитывает шаблон сайта и расположение компонента.

Адрес метод приводит к нижнему регистру хоста и подставляет схему, если ее нет.

## Примеры

**Пример.** Код выводит адрес рамки для записи с идентификатором `1`:

```php
<?php
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export(UrlPreview::getInnerFrameUrl(1, 'rutube'));
```

Код выведет:

```text
'/bitrix/components/bitrix/main.urlpreview/frame.php?id=1&provider=rutube'
```

## Смотрите также

- [fetchVideoMetaData](fetch-video-metadata.md)
- [sign](sign.md)
