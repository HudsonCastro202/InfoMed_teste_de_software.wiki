# Modelagem de Teste de API — Login Inválido

## Técnica Utilizada
Particionamento de Equivalência

| Partição | Entrada | Resultado Esperado |
|---|---|---|
| P1 | Email inválido | Erro |
| P2 | Senha inválida | Erro |

---

# Caso de Teste

## CT01

```json
{
  "email": "errado@email.com",
  "senha": "111111"
}
```

Resultado esperado:
Credenciais inválidas