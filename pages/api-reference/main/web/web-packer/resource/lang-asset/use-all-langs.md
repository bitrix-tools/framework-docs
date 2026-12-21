---
title: Включить все языки LangAsset::useAllLangs
description: Метод LangAsset::useAllLangs заставляет getContent читать фразы для всех языков из каталога lang, а не только для текущего.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LangAsset::useAllLangs` включает чтение фраз для всех языков. По умолчанию ресурс читает только текущий язык.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\LangAsset`:

```php
public function useAllLangs($use)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| use\* | `bool` | Читать все языки |

## Возвращаемое значение

Текущий объект ресурса — для цепочки вызовов.

## Особенности

- Значение приводится к `bool`: строка `'1'` включает режим, `'0'` выключает.
- Список языков метод не принимает: он берет имена каталогов из `/bitrix/modules/main/lang/`. Список читается один раз и запоминается в статической переменной.
- Языки без фраз в результат [getContent](../asset/get-content.md) не попадают: пустой массив пропускается.
- Режим влияет только на чтение файла. Заданный массив фраз метод не затрагивает: такой ресурс всегда отдает фразы под текущим языком.
- Сборка передает в метод значение из профиля модуля: [Profile::useAllLangs](../profile/use-all-langs.md).

## Примеры

**Пример.** Код читает фразы файла модуля для одного языка и для всех языков:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\LangAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = '/bitrix/modules/main/classes/general/time.php';

$one = new LangAsset($path);
echo implode(', ', array_keys($one->getContent())) . PHP_EOL;

$all = (new LangAsset($path))->useAllLangs(true);
$content = $all->getContent();
echo implode(', ', array_keys($content)) . PHP_EOL;
echo json_encode($content['en'], JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
ru
en, ru
{"tz_local_time":"(local server time)"}
```

## Смотрите также

- [Asset::getContent](../asset/get-content.md)
- [Profile::useAllLangs](../profile/use-all-langs.md)
