---
title: StringHelper — преобразование строк
description: Класс Bitrix\Main\Text\StringHelper переводит строки в верхний регистр, меняет стиль имен между camelCase и snake_case, заменяет подстроки в массивах и проверяет, можно ли привести значение к строке.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Text`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `StringHelper` собирает статические методы для частых операций со строками. Методы `camel2snake` и `snake2camel` переводят имена между стилями `CamelCase` и `snake_case`, например имя свойства объекта в код поля. Метод `str_replace` заменяет подстроки в строке или в массиве строк и пропускает вложенные массивы. Метод `isStringable` проверяет значение перед приведением к строке.

Чтобы перевести между стилями ключи массива, используйте класс [Engine\Response\Converter](../../engine/response/converter/index.md). Он вызывает методы `camel2snake` и `snake2camel` этого класса.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [strtoupper](strtoupper.md) | Переводит строку в верхний регистр и запоминает результат до конца работы скрипта | |
| [camel2snake](camel2snake.md) | Переводит имя из `CamelCase` в `snake_case` | |
| [snake2camel](snake2camel.md) | Переводит имя из `snake_case` или `SNAKE_CASE` в `CamelCase` или `camelCase` | |
| [str_replace](str-replace.md) | Заменяет подстроки в строке или в элементах первого уровня массива | |
| [isStringable](is-stringable.md) | Проверяет, можно ли привести значение к строке | |

## Смотрите также

- [Engine\Response\Converter](../../engine/response/converter/index.md)
- [Encoding](../encoding/index.md)
- [UtfSafeString](../utf-safe-string/index.md)
