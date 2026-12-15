---
title: Завершить выполнение запроса HttpApplication::finish
description: Метод HttpApplication::finish объявлен для завершения запроса, но ничего не делает. Чтобы отправить ответ и завершить скрипт, используйте Application::end.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpApplication::finish` ничего не делает. По описанию в коде ядра он завершает выполнение запроса, но тело метода пустое. Метод не отправляет ответ, не запускает фоновые задачи и не останавливает скрипт.

Чтобы отправить ответ и завершить скрипт, используйте метод [Application::end](../application/end.md).

Сигнатура метода в классе `Bitrix\Main\HttpApplication`:

```php
public function finish()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код вызывает метод и продолжает работу:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Application::getInstance()->finish();

echo 'still running';
```

Код выведет `still running`.

## Смотрите также

- [Application::end](../application/end.md)
- [Application::terminate](../application/terminate.md)
