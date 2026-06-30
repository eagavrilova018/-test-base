---
id: 21714
title: "Замещение, переназначение задач"
status: ready          # Готов/В процессе/Черновик и т.п. — исходный статус из Test IT
priority: medium
automated: false
author: "Екатерина Гаврилова"
created: 2026-05-21T14:21:44
duration: 10m
tags: []
---

## Предусловия
- Postman коллекция: MDA Cloud -> Orgstruct -> Замещения и совмещения
- Проперти тенанта: modules.substitution.enable = true
- Создан дивизион "Дивизион Центр"
...

## Шаги

1. **Действие:** С токена пользователя 1 POST /api/orgstruct/substitutions...
   **Ожидаемый результат:** 200 OK. Статус заявки: PENDING_APPROVAL

2. **Действие:** ...
   **Ожидаемый результат:** ...

## Постусловия
...
