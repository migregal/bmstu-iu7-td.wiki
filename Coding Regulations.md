# Регламенты кодирования

## Коммиты
1. Текст на английском.
1. Формат: ```#<номер issue>: <текст коммита>```.
1. Максимальная длина - 50 символов.

## Ветвление
1. Отдельная ветка(-и) под каждый issue. Формат: ```feature/<номер issue>```.
1. По завершении работа создается pull request в ветку develop, в сопровождающем сообщении указывается соответствующий issue, ветка удаляется.
1. По достижению Milestone создаётся pull request из ветки develop в ветку master.

## Оформление исходного кода

1. Оформление кода:
    * TypeScript - в соответствии со [style guide](https://google.github.io/styleguide/tsguide.html)'ом.
    * Golang - в соответствии со [style guide](https://github.com/golang/go/wiki/CodeReviewComments)'ом.
1. [Правила](https://restapitutorial.ru/lessons/restfulresourcenaming.html) создания url-адресов.
1. Линтер:
    * [ESLint](https://eslint.org/) - для TypeScript.
    * [golangci-lint](https://golangci-lint.run/usage/linters/) - для Golang.
