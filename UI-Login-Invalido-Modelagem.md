# Modelagem — Teste de Interface Login Inválido

## Técnica Utilizada
Particionamento de Equivalência

| Partição | Entrada | Resultado Esperado |
|---|---|---|
| P1 | Credenciais inválidas | Login inválido |
| P2 | Credenciais válidas | Login realizado |

---

# Caso de Teste

## CT02 — Login inválido

| Campo | Valor |
|---|---|
| E-mail | errado@erro.com |
| Senha | 111111 |

Resultado esperado:
Login inválido