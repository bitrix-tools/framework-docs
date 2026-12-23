---
title: Вычислить хеш файла File::initHash
description: Метод File::initHash вычисляет хеш, по которому загрузчик находит файл в сессии и во временном каталоге.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::initHash` вычисляет хеш файла. По этому хешу загрузчик находит файл в сессии и называет каталог с его копиями.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public static function initHash($file = array())
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| file | `array` | Задает данные файла. Метод читает ключи `id` и `name`. По умолчанию — пустой массив |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку. Ее вид зависит от ключа `id`:

| Значение `id` | Результат |
| --- | --- |
| Слово `file` и цифры, например `file145` | Значение `id` без изменений |
| Другое непустое значение | MD5-хеш от `id` |
| Пустое значение или ключа нет | MD5-хеш от `name` |

## Особенности

- Хеш не зависит от содержимого файла. У двух файлов с одним `id` хеш одинаковый, даже если имена разные.
- Хеш не секретный — его можно вычислить по `id`. Не используйте его как доказательство права на файл. Проверяйте привязку к `CID` методом [FileInputUtility::checkFile](../../file-input-utility/check-file.md).
- Если нет ни `id`, ни `name`, метод возвращает хеш пустой строки. Передавайте хотя бы один ключ.

## Примеры

**Пример.** Код вычисляет хеш для трех вариантов данных:

```php
<?php
use Bitrix\Main\UI\Uploader\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(File::initHash(['id' => 'file145', 'name' => 'passport.txt']));
var_dump(File::initHash(['id' => 'unit_passport', 'name' => 'passport.txt']) === md5('unit_passport'));
var_dump(File::initHash(['name' => 'passport.txt']) === md5('passport.txt'));
```

Код выведет:

```text
string(7) "file145"
bool(true)
bool(true)
```

## Смотрите также

- [File::getHash](get-hash.md)
- [File::deleteFile](delete-file.md)
- [FileInputUtility::checkFile](../../file-input-utility/check-file.md)
