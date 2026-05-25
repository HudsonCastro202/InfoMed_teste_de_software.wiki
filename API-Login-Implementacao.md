# Implementação do Teste no Postman

## Endpoint

POST https://postman-echo.com/post

---

# Body

```json
{
  "email": "teste@exdex.com",
  "senha": "123456"
}
```

---

# Script de Teste

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

---

# Collection Exportada

Arquivo JSON da Collection utilizada no Postman:

[login_collection.json](https://github.com/HudsonCastro202/InfoMed_teste_de_software/blob/main/postman/login_collection.json)

---

# Evidências da Execução

A execução da requisição foi realizada utilizando Postman.

Testes executados:
- Status code deve ser 200
- Body possui email

Resultado:
- 2 testes aprovados
- Status HTTP 200 OK