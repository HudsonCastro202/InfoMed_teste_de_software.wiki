# Documentação da API — Login Inválido

## Endpoint

POST /login

---

# Descrição

Validação de credenciais incorretas.

---

# Body

```json
{
  "email": "errado@email.com",
  "senha": "111111"
}
```

---

# Resultado Esperado

```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas"
}
```