# Implementação do Teste no Postman

## Endpoint

POST https://postman-echo.com/post

---

# Body

```json
{
  "email": "errado@email.com",
  "senha": "111111"
}
```

---

# Script de Teste

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

---

# Collection Utilizada

https://github.com/HudsonCastro202/InfoMed_teste_de_software/blob/main/postman/login_collection.json