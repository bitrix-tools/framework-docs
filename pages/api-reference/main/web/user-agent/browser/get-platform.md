---
title: Получить платформу Browser::getPlatform
description: Метод Browser::getPlatform возвращает платформу браузера, например Windows, macOS, iOS или Android.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Browser::getPlatform` возвращает платформу, то есть операционную систему устройства.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Browser`:

```php
public function getPlatform(): ?string
```

## Возвращаемое значение

Метод возвращает строку или `null`, если платформа не определена. Для приложений Битрикс24 детектор ядра задает `Windows`, `macOS`, `Linux`, `iOS` или `Android`. Для обычных браузеров значение берется из базы `browscap` PHP, например `Win10`.

## Особенности

- Значения не нормализуются. Строки `Windows`, `macOS`, `iOS` и `Android` совпадают со значениями перечисления `Bitrix\Main\Web\UserAgent\Platform`, поэтому их можно привести к нему методом `Platform::tryFrom`. Для `Linux` и значений из `browscap` метод вернет `null`.

## Примеры

**Пример.** Код получает платформу приложения Битрикс24 для компьютера:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$browser = Browser::detect('BitrixDesktop/15.0 (Mac OS X 14.0)');

echo $browser->getPlatform();
```

Код выведет `macOS`.

## Смотрите также

- [Browser::setPlatform](set-platform.md)
- [Browser::detect](detect.md)
