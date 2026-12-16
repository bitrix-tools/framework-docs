---
title: ApplicationManager — список приложений для паролей приложений
description: Класс Bitrix\Main\Authentication\ApplicationManager собирает приложения для паролей приложений из обработчиков события OnApplicationsBuildList и проверяет адрес запроса для приложения.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Authentication`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ApplicationManager` хранит список приложений, для которых пользователь создает пароли приложений. Приложение — наследник класса [Application](../application/index.md). Модули добавляют свои приложения обработчиками события `OnApplicationsBuildList` модуля `main`.

Класс нужен в двух задачах:

- показать пользователю приложения — метод [getApplications](get-applications.md), а пароль для выбранного приложения создает [ApplicationPasswordTable](../application-password-table/index.md),
- проверить, что приложение может открыть текущий адрес, — метод [checkScope](check-scope.md).

Ядро вызывает [checkScope](check-scope.md) на каждом хите, если в контексте авторизации есть идентификатор приложения. Подробнее — на странице метода.

Объект класса один на хит. Его возвращает метод [getInstance](get-instance.md), конструктор класса защищенный.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getInstance](get-instance.md) | Возвращает объект класса и при первом вызове собирает список приложений | |
| [getApplications](get-applications.md) | Возвращает список приложений, отсортированный по ключу `SORT` | |
| [checkScope](check-scope.md) | Проверяет, что приложение может открыть адрес текущего запроса | |

## Смотрите также

- [Application](../application/index.md)
- [ApplicationPasswordTable](../application-password-table/index.md)
