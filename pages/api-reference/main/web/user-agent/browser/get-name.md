---
title: Получить название браузера Browser::getName
description: Метод Browser::getName возвращает название браузера или приложения Битрикс24, например Bitrix24.Mobile.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Browser::getName` возвращает название браузера или приложения.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Browser`:

```php
public function getName(): ?string
```

## Возвращаемое значение

Метод возвращает строку или `null`, если название не определено. Для приложений Битрикс24 детектор ядра задает названия `Bitrix24.Desktop`, `Bitrix24.Mobile`, `Bitrix24.Disk` и `Bitrix24.DAV`. Названия обычных браузеров берутся из базы `browscap` PHP, если она подключена.

## Особенности

- Без базы `browscap` метод вернет `null` для обычных браузеров, например Chrome или Firefox. Подробнее — на странице [detect](detect.md).

## Примеры

**Пример.** Код проверяет, открыта ли страница в мобильном приложении Битрикс24:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$browser = Browser::detect('Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) BitrixMobile/Version=50');

if ($browser->getName() === 'Bitrix24.Mobile')
{
    echo 'Мобильное приложение';
}
```

Код выведет `Мобильное приложение`.

## Смотрите также

- [Browser::setName](set-name.md)
- [Browser::detect](detect.md)
