---
title: Dispatcher — обработка пользовательских полей из интерфейса
description: Класс Bitrix\Main\UserField\Dispatcher принимает запросы на создание, изменение, удаление и проверку пользовательских полей, выводит их HTML и собирает нужные полям ресурсы.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UserField`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Dispatcher` обслуживает запросы интерфейса к пользовательским полям. Серверный скрипт `main/tools/uf.php` передает объекту действие `add`, `update`, `delete` или `validate` и получает готовый ответ для JavaScript.

Объект собирает в одном ответе HTML нескольких полей и ресурсы, которые им нужны. Методы менеджера полей и класс `Renderer` выводят одно поле за вызов, `Dispatcher` обрабатывает набор полей и возвращает общий результат.

Запросы на изменение самих полей класс защищает подписью. Без верной подписи `createField`, `editField` и `deleteField` вернут `false`.

Общий объект возвращает [instance](instance.md). Отдельный объект, не связанный с общим, создает [__construct](construct.md).

Подробнее о выводе полей — в статье [Отрисовка пользовательских полей в главном модуле](../../../../cms-basics/userfields-main-rendering.md).

## Порядок работы

Объект накапливает данные между вызовами, а затем обрабатывает их одним методом.

1. Задайте объект вывода методом [setView](set-view.md).
2. Накопите поля. Метод [addField](add-field.md) добавляет поле к выводу, [validateField](validate-field.md) — к проверке значений. Методы [createField](create-field.md), [editField](edit-field.md) и [deleteField](delete-field.md) меняют сами описания полей.
3. Вызовите [getResult](get-result.md). Метод обработает накопленное, вернет массив с ключами `FIELD`, `ERROR` и `ASSET` и сбросит состояние объекта.

## Подписи

Методы `createField`, `editField` и `deleteField` проверяют ключ `SIGNATURE` в описании поля. Подпись считает [getCreateSignature](get-create-signature.md) по коду объекта `ENTITY_ID`.

Поля для вывода подписывают методом [getSignature](get-signature.md) по коду объекта, коду поля, значению и контексту. Метод [getResult](get-result.md) проверяет эту подпись перед выводом поля.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [instance](instance.md) | Возвращает общий объект класса | |
| [__construct](construct.md) | Создает отдельный объект | |
| [setLanguage](set-language.md) | Задает язык подписей полей | |
| [createField](create-field.md) | Создает пользовательское поле | |
| [editField](edit-field.md) | Изменяет пользовательское поле | |
| [deleteField](delete-field.md) | Удаляет пользовательское поле | |
| [validateField](validate-field.md) | Добавляет поле к проверке значений | |
| [addField](add-field.md) | Добавляет поле к обработке | |
| [getResult](get-result.md) | Возвращает результат обработки и сбрасывает состояние | |
| [setView](set-view.md) | Задает объект вывода | |
| [getView](get-view.md) | Возвращает объект вывода | |
| [getSignatureManager](get-signature-manager.md) | Возвращает менеджер подписей | |
| [setSignatureManager](set-signature-manager.md) | Задает менеджер подписей | |
| [getSignature](get-signature.md) | Возвращает подпись данных поля | |
| [getCreateSignature](get-create-signature.md) | Возвращает подпись запроса на изменение поля | |

## Смотрите также

- [Отрисовка пользовательских полей в главном модуле](../../../../cms-basics/userfields-main-rendering.md)
- [BaseType](../types/base-type/index.md)
- [UserFieldTable](../../user-field-table/index.md)
