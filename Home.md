# API-6SEM — Testes

Guia direto para qualquer dev escrever e rodar testes sem depender de ninguém.

| Repositório | Stack | Unitário | Integração |
|---|---|---|---|
| [API-6SEM-BACKEND](https://github.com/DenariusData/API-6SEM-BACKEND) | Django + pytest | `pytest tests/unit` | `pytest tests/integration` |
| [API-6SEM-FRONTEND](https://github.com/DenariusData/API-6SEM-FRONTEND) | Vue 3 + Vitest | `npm run test:unit` | `npm run test:integration` |

**Páginas:** [[Testes unitários|Unit-Tests]] · [[Testes de integração|Integration-Tests]]

---

## Unitário ou integração?

| O que você está testando | Tipo |
|---|---|
| Uma função, regra, service, decorator ou componente isolado | **Unitário** |
| Endpoint HTTP gravando ou lendo do banco de verdade | **Integração** (backend) |
| Tela + `fetch` + headers + resposta da API, tudo junto | **Integração** (frontend) |

Na dúvida, comece pelo unitário. A integração cobre o caminho principal e os erros que o usuário vê.

---

## Fluxo do dev

```mermaid
flowchart LR
  A[Tarefa] --> B{Regra isolada?}
  B -- sim --> C[Teste unitário]
  B -- não --> D[Teste de integração]
  C --> E[Roda local]
  D --> E
  E -- falhou --> F[Corrige]
  F --> E
  E -- passou --> G[Commit e PR]
  G --> H[CI]
  H -- vermelho --> F
  H -- verde --> I[Review e merge]
```

1. **Antes de codar**, escreva ou ajuste o teste do comportamento que vai mudar. Se for bug, o primeiro teste reproduz o bug e falha.
2. **Escolha o tipo** pela tabela acima e crie o arquivo em `tests/unit/` ou `tests/integration/`.
3. **Rode só o seu teste** enquanto desenvolve (`-k` no pytest, watch no Vitest).
4. **Rode a suíte inteira** do tipo antes do commit.
5. **Abra o PR.** O CI roda `lint → unit-tests → integration-tests`. Só vai para review com tudo verde.
6. **CI vermelho?** Rode localmente o mesmo comando do job que falhou: são os comandos desta wiki.

---

## Regras

- PR que muda comportamento traz teste.
- Unitário não acessa banco, rede, Ollama nem backend.
- Integração cria os próprios dados; não depende de seed manual nem de outro teste.
- Ollama (IA) sempre mockado: o CI não tem modelo.
- O nome do teste diz o comportamento: `test_rejects_expired_token`, `it('shows the server message when login fails')`.
