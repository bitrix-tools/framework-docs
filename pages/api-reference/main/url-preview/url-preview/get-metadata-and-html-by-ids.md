---
title: Получить метаданные и HTML по идентификаторам UrlPreview::getMetadataAndHtmlByIds
description: Метод UrlPreview::getMetadataAndHtmlByIds возвращает записи метаданных по списку идентификаторов и добавляет HTML для внутренних страниц.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::getMetadataAndHtmlByIds` возвращает метаданные для списка идентификаторов. Для записей внутренних страниц метод добавляет HTML-код предпросмотра и проверяет доступ пользователя.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function getMetadataAndHtmlByIds(array $ids, $checkAccess = true, $userId = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ids\* | `array` | Идентификаторы записей метаданных |
| checkAccess | `bool` | Проверять доступ пользователя к внутренней странице. По умолчанию — `true` |
| userId | `int` | Идентификатор пользователя для проверки доступа. Значение `0` означает текущего пользователя |

## Возвращаемое значение

Массив записей, где ключ — идентификатор записи. Метод возвращает `false`, если предпросмотр выключен. Пустой массив означает, что подходящих записей нет.

## Особенности

Записи типа `TYPE_TEMPORARY` в выборку не попадают.

Запись внутренней страницы без доступа пользователя метод пропускает. Такую запись в результате нет.

Если у статической записи истекла дата `DATE_EXPIRE`, метод обновляет метаданные. Когда обновление не удалось, запись в результат не попадает.

## Примеры

**Пример.** Код сохраняет метаданные внешней страницы, запрашивает запись по идентификатору без проверки доступа и удаляет ее:

```php
<?php
use Bitrix\Main\UrlPreview\UrlMetadataTable;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$metadata = false;
try
{
	$metadata = UrlPreview::getMetadataByUrl('https://www.bitrix24.ru/');
	$id = (int)$metadata['ID'];

	$result = UrlPreview::getMetadataAndHtmlByIds([$id], false);

	echo 'id: ' . var_export($id, true) . PHP_EOL;
	echo 'keys: ' . var_export(array_keys($result), true) . PHP_EOL;
	echo 'title: ' . var_export($result[$id]['TITLE'], true) . PHP_EOL;
	echo 'has html key: ' . var_export(isset($result[$id]['HTML']), true) . PHP_EOL;
}
finally
{
	if (is_array($metadata) && isset($metadata['ID']))
	{
		UrlMetadataTable::delete($metadata['ID']);
		echo 'deleted: ' . var_export($metadata['ID'], true) . PHP_EOL;
	}
}
```

Код выведет:

```text
id: 30
keys: array (
  0 => 30,
)
title: 'Битрикс24: 5 важных инструментов для бизнеса'
has html key: false
deleted: 30
```

Ключа `HTML` в записи внешней страницы нет: метод добавляет его только записям типа `TYPE_DYNAMIC`.

## Смотрите также

- [getMetadataByIds](get-metadata-by-ids.md)
- [checkDynamicPreviewAccess](check-dynamic-preview-access.md)
