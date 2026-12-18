---
title: Renderer — вывод пользовательского поля в заданном режиме
description: Класс Bitrix\Main\UserField\Renderer хранит описание поля и дополнительные параметры и выводит поле методом renderField менеджера полей в режиме из ключа mode.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UserField`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Renderer` выводит готовое описание пользовательского поля в выбранном режиме. Режим задают ключом `mode` в дополнительных параметрах, значение берут из констант `MODE_VIEW` и `MODE_EDIT` класса [BaseType](../types/base-type/index.md).

Класс нужен, когда методов `GetPublicView` и `GetPublicEdit` менеджера полей не хватает. Например, чтобы вывести поле в режиме административной формы или получить значение без разметки. Объект хранит описание поля и параметры вывода, поэтому их можно заменить перед вызовом [render](render.md).

Для стандартного вывода в публичной части вызывайте методы менеджера полей напрямую. Как устроен вывод поля, читайте в статье [Отрисовка пользовательских полей в главном модуле](../../../../cms-basics/userfields-main-rendering.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект с описанием поля и дополнительными параметрами | |
| [render](render.md) | Выводит поле методом `renderField` менеджера полей | |
| [getMode](get-mode.md) | Возвращает режим из свойства `mode` | |
| [setMode](set-mode.md) | Записывает режим в свойство `mode` | |
| [getUserField](get-user-field.md) | Возвращает описание поля | |
| [setUserField](set-user-field.md) | Заменяет описание поля | |
| [setAdditionalParameter](set-additional-parameter.md) | Записывает один дополнительный параметр | |
| [getAdditionalParameter](get-additional-parameter.md) | Возвращает один дополнительный параметр | |
| [setAdditionalParameters](set-additional-parameters.md) | Заменяет все дополнительные параметры | |

## Смотрите также

- [BaseType](../types/base-type/index.md)
- [Отрисовка пользовательских полей в главном модуле](../../../../cms-basics/userfields-main-rendering.md)
