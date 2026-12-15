---
title: Проверить доступность сессии FileInputUtility::isAccessible
description: Метод FileInputUtility::isAccessible проверяет, может ли код начать сессию, в которой класс хранит список файлов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileInputUtility::isAccessible` проверяет, может ли код начать сессию. Вызывайте его перед проверкой файлов в коде, который может выполняться после отправки заголовков ответа. Например, так делает класс `Bitrix\Main\UserField\Types\FileType`, когда сохраняет пользовательское поле.

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public function isAccessible(): bool
```

## Возвращаемое значение

Метод вызывает `isAccessible` у объекта сессии из [Application::getSession](../../application/get-session.md) и возвращает его результат. Объект `Bitrix\Main\Session\Session` возвращает:

- `false`, если настройка PHP `session.use_cookies` включена и заголовки ответа уже отправлены,
- `true` в остальных случаях.

## Особенности

- Метод не проверяет, началась ли сессия. Если сессия началась до отправки заголовков, метод вернет `false`, но остальные методы класса продолжат читать ее данные.
- Если метод вернул `false`, не сохраняйте идентификаторы файлов из запроса без другой проверки.
- Значение `true` не означает, что поле или файл зарегистрированы.

## Примеры

**Пример.** Код проверяет сессию до вывода страницы:

```php
<?php
use Bitrix\Main\UI\FileInputUtility;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(FileInputUtility::instance()->isAccessible());
```

Код выведет `bool(true)`.

## Смотрите также

- [FileInputUtility::checkFiles](check-files.md)
- [Сессии](../../../../framework/sessions.md)
