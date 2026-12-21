---
title: Получить префиксы кодов фраз Profile::getDeleteLangPrefixes
description: Метод Profile::getDeleteLangPrefixes возвращает префиксы, которые сборка убирает из кодов языковых фраз.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::getDeleteLangPrefixes` возвращает префиксы кодов фраз.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function getDeleteLangPrefixes()
```

## Возвращаемое значение

Значение, которое записал метод [deleteLangPrefixes](delete-lang-prefixes.md). У нового профиля — пустой массив.

## Особенности

- Метод отдает значение как есть: если в [deleteLangPrefixes](delete-lang-prefixes.md) передали строку, вернется строка, хотя докблок обещает массив.
- Список префиксов сборка передает в [LangAsset::deletePrefixes](../lang-asset/delete-prefixes.md).
- Метод не проверяет содержимое списка.

## Примеры

**Пример.** Код выводит префиксы у нового профиля и после сеттера:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo json_encode((new Profile())->getDeleteLangPrefixes()) . PHP_EOL;
echo json_encode((new Profile())->deleteLangPrefixes(['tz_', 'DEMO_'])->getDeleteLangPrefixes()) . PHP_EOL;
```

Код выведет:

```text
[]
["tz_","DEMO_"]
```

## Смотрите также

- [Profile::deleteLangPrefixes](delete-lang-prefixes.md)
- [LangAsset::deletePrefixes](../lang-asset/delete-prefixes.md)
