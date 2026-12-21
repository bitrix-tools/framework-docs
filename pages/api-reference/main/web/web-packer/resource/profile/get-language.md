---
title: Получить язык модуля Profile::getLanguage
description: Метод Profile::getLanguage возвращает язык модуля, который сборка пишет в поле module.language, или null, если язык не задан.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::getLanguage` возвращает язык модуля. Сборка пишет его в JS как `module.language`.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function getLanguage()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `string` | Язык задали методом [setLanguage](set-language.md) |
| `null` | Язык не задавали |

## Особенности

- У нового профиля язык не задан: метод возвращает `null`, а сборка пишет в `module.language` текущий язык портала.
- Значение — только пометка языка в JS. Фразы читаются для текущего языка портала, а не для значения из профиля.
- Метод не проверяет, что такой язык установлен на портале.

## Примеры

**Пример.** Код выводит язык у нового профиля и после сеттера:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((new Profile())->getLanguage());
echo (new Profile())->setLanguage('en')->getLanguage() . PHP_EOL;
```

Код выведет:

```text
NULL
en
```

## Смотрите также

- [Profile::setLanguage](set-language.md)
- [LangAsset — языковой ресурс пакета](../lang-asset/index.md)
