# REST API:

Для получения информацию по клиенту, по его родственникам, а также по его документам, нужно сделать 3 запроса:

1. /clients/{id} - данные по клиенту: (id, name, age)
2. /clients/{id}/documents - данные по документам: (id, type, number, issueDate, expiryDate)
3. /clients/{id}/relatives - данные по родственникам: (id, relationType, name, age)

# GraphQL:

В случае с GraphQL можно получить данные по трём сущностям за один запрос:

```
query {
  client(id: "1") {
    id
    name
    age
    documents {
      id
      type
      number
      issueDate
      expiryDate
    }
    relatives {
      id
      name
      relationType
      age
    }
  }
}
```

Так же, преимущество в гибкости: при необходимости можно убрать из запроса любую сущность или конкретное поле,
получая только нужные данные и экономя трафик и вычислительные ресурсы сервера.