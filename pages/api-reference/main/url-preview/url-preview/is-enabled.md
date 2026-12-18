---
title: Проверить предпросмотр UrlPreview::isEnabled
description: Метод UrlPreview::isEnabled проверяет опцию url_preview_enable модуля main и сообщает, включен ли предпросмотр ссылок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::isEnabled` сообщает, включен ли предпросмотр ссылок в настройках модуля. Другие методы класса вызывают его перед чтением и сохранением метаданных.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function isEnabled()
```

## Возвращаемое значение

`true`, если опция `url_preview_enable` модуля `main` равна `Y`, и `false` в остальных случаях.

## Особенности

Метод читает значение опции один раз за запрос и дальше возвращает запомненный результат. Поэтому смена опции в том же запросе на ответ метода не влияет.

Значение по умолчанию для опции — `N`, то есть на новой установке предпросмотр выключен.

## Примеры

**Пример.** Код выводит значение опции и результат метода:

```php
<?php
use Bitrix\Main\Config\Option;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo 'option: ' . var_export(Option::get('main', 'url_preview_enable', 'N'), true) . PHP_EOL;
echo 'isEnabled: ' . var_export(UrlPreview::isEnabled(), true) . PHP_EOL;
```

Код выведет:

```text
option: 'Y'
isEnabled: true
```

Метод возвращает `true`, когда опция `url_preview_enable` равна `Y`.

## Смотрите также

- [getMetadataByUrl](get-metadata-by-url.md)
- [isUrlCached](is-url-cached.md)
