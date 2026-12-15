---
title: Получить минимальную длину слова Helper::getMinTokenSize
description: Метод Helper::getMinTokenSize возвращает минимальную длину слова для полнотекстового поиска из настроек соединения по умолчанию или 3.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Helper::getMinTokenSize` возвращает минимальную длину слова для полнотекстового поиска в символах. Методы [parseFulltextPhrase](parse-fulltext-phrase.md) и [matchAgainstWildcard](match-against-wildcard.md) отбрасывают слова короче этой длины, если ее не задали аргументом.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Helper`:

```php
public static function getMinTokenSize()
```

## Возвращаемое значение

Метод возвращает значение параметра `ft_min_token_size` из настроек соединения по умолчанию. Если параметра нет, метод возвращает `3` — значение константы `Helper::FT_MIN_TOKEN_SIZE`.

Задайте параметр в файле `.settings.php` рядом с параметрами подключения к базе данных:

```php
'connections' => [
    'value' => [
        'default' => [
            'className' => '\\Bitrix\\Main\\DB\\MysqliConnection',
            // параметры подключения
            'ft_min_token_size' => 2,
        ],
    ],
],
```

## Особенности

- Метод читает настройки один раз, запоминает значение до конца выполнения скрипта и возвращает его как есть, без приведения типа.
- Метод не читает настройки сервера базы данных. Если сервер индексирует слова другой длины, задайте ту же длину в `ft_min_token_size`.
- Модуль `main` использует ту же длину в поисковом индексе — классы [Content](../../../../search/content/index.md) и `Bitrix\Main\Search\MapBuilder` вызывают этот метод.

## Примеры

**Пример.** Код выводит минимальную длину слова:

```php
<?php
use Bitrix\Main\ORM\Query\Filter\Helper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Helper::getMinTokenSize();
```

Если в настройках соединения нет параметра `ft_min_token_size`, код выведет `3`.

## Смотрите также

- [Helper::parseFulltextPhrase](parse-fulltext-phrase.md)
- [Helper::matchAgainstWildcard](match-against-wildcard.md)
