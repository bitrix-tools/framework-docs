---
title: Подключить языковой файл темы EventMessageThemeCompiler::includeThemeLang
description: Метод EventMessageThemeCompiler::includeThemeLang подключает языковой файл из каталога темы оформления. Без аргумента метод читает файл .description.php.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::includeThemeLang` подключает языковой файл из каталога темы оформления. Тем самым локализованные фразы темы становятся доступны в ее коде.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
final public function includeThemeLang($relativePath = "")
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| relativePath | `string` | Путь к файлу внутри каталога темы, например `header.php`. По умолчанию — `.description.php` |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод строит путь из корня сайта и каталога темы, затем регистрирует файл для загрузки сообщений. Код метода менять нельзя, он объявлен `final`.

Фразы из файла подключаются при первом обращении к ним. Если языкового файла нет, обращение возвращает пустое значение без сообщения об ошибке.

`execute` вызывает метод для `header.php` перед выполнением пролога и для `footer.php` перед выполнением эпилога.

## Примеры

**Пример.** Код подключает языковые фразы шапки темы `mail_user` и выводит одну из них:

```php
<?php
use Bitrix\Main\Localization\Loc;
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler('mail_user', '<p>Тело письма</p>', true);
$compiler->includeThemeLang('header.php');

echo Loc::getMessage('MAIL_USER_TITLE') . PHP_EOL;
```

Код выведет:

```text
Почта Битрикс24
```

## Смотрите также

- [EventMessageThemeCompiler::execute](execute.md)
- [Статья «Почта»](../../../../cms-basics/mail.md#themes)
