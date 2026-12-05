# API-6SEM — Testes

Guia direto para qualquer dev escrever e rodar testes sem depender de ninguém.

| Repositório | Stack | Unitário | Integração |
|---|---|---|---|
| [API-6SEM-BACKEND](https://github.com/DenariusData/API-6SEM-BACKEND) | Django + pytest | `pytest tests/unit` | `pytest tests/integration` |
| [API-6SEM-FRONTEND](https://github.com/DenariusData/API-6SEM-FRONTEND) | Vue 3 + Vitest | `npm run test:unit` | `npm run test:integration` |

**Páginas:** [[Testes unitários|Unit-Tests]] · [[Testes de integração|Integration-Tests]]

---

## O que é cada teste

**Teste unitário** verifica **uma unidade sozinha** (uma função, um service, um decorator ou um componente). Tudo em volta dela, como banco, rede, Ollama ou backend, vira mock. Quando falha, aponta *onde* está o erro.

**Teste de integração** verifica **várias unidades trabalhando juntas com infraestrutura real**. No backend, isso é request HTTP → view → service → ORM → PostgreSQL. No frontend, é tela → `fetch` → rede → tela atualizada. Quando passa, prova que as peças *se encaixam*.

| | Unitário | Integração |
|---|---|---|
| Escopo | uma peça | um fluxo inteiro |
| Dependências | mockadas | reais (só a IA e, no front, a API são simuladas) |
| Velocidade | < 1 s, sem Docker | segundos; o backend precisa de Docker |
| Quantidade | muitos | menos, um por critério de aceite |
| Quando falha | mostra a linha exata | mostra que o fluxo quebrou |

## Como os dois se conversam

Um não chama o outro, mas eles se completam:

- **O mock do unitário é uma suposição, e o teste de integração confere essa suposição.** O unitário de `responder_pergunta` troca `buscar_trechos` por mock. O de integração de `/api/perguntas/` executa view, service e banco de verdade. No front, o unitário do `LoginView` troca o `fetch` por `vi.fn()`, e o de integração sobe o `App.vue` inteiro com `fetch` real interceptado pelo MSW.
- **A integração só roda se o unitário passar.** No CI, o job de integração tem `needs:` no job unitário: o unitário falha em segundos e evita subir banco à toa.
- **Front e back se encontram no contrato da API.** As respostas que o MSW finge no front (ex.: `POST /perguntas/` → `{ resposta, encontrou, fontes }`) imitam o que os testes de integração do back validam no servidor. **Nada confere automaticamente que os dois batem.** Se mudar o formato de uma resposta no back, atualize o handler do MSW no front no mesmo ciclo.

```text
API-6SEM-BACKEND                           API-6SEM-FRONTEND
├── tests/unit/          ← unitário        ├── tests/unit/          ← unitário
└── tests/integration/   ← integração      └── tests/integration/   ← integração
                                               ├── server.js   (MSW)
                                               └── setup.js
```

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
  H -- verde --> S[SonarQube Cloud]
  S -- linha nova sem teste --> F
  S -- Quality Gate verde --> I[Review e merge]
```

1. **Antes de codar**, escreva ou ajuste o teste do comportamento que vai mudar. Se for bug, o primeiro teste reproduz o bug e falha.
2. **Escolha o tipo** pela tabela acima e crie o arquivo em `tests/unit/` ou `tests/integration/`.
3. **Rode só o seu teste** enquanto desenvolve (`-k` no pytest, watch no Vitest).
4. **Rode a suíte inteira** do tipo antes do commit.
5. **Abra o PR.** O CI roda lint, unitário e integração e manda o resultado e a cobertura para o SonarQube Cloud.
6. **CI vermelho?** Rode localmente o mesmo comando do job que falhou: são os comandos desta wiki.
7. **Veja o que o Sonar aponta.** No check *SonarCloud Code Analysis* do PR, abra a cobertura do código novo: o Sonar marca cada linha e condição que nenhum teste executa. Essa lista é o que falta testar. Escreva teste para as que têm regra, até o Quality Gate ficar verde (pelo menos 80% de cobertura no código novo). Só vai para review com tudo verde.

---

## Responsabilidades

| Quem | O quê |
|---|---|
| **Dev da tarefa** | Escreve os testes unitários e de integração **no mesmo PR** da funcionalidade. Na integração, um teste por critério de aceite da tarefa no Jira (é o padrão dos testes que já existem). |
| **Revisor do PR** | Lê os testes e confere se o comportamento novo e os erros têm teste. A quantidade o Sonar já conferiu; o revisor olha a qualidade. Sem teste, pede antes de aprovar (o PR precisa de 1 aprovação). |
| **Quem quebrou um teste** | Corrige o código ou atualiza o teste no próprio PR. Teste só é apagado se o comportamento deixou de existir, e isso é dito na descrição do PR. |
| **Quem achou teste quebrado no `develop`** | Abre a correção na hora ou avisa quem fez o último merge. `develop` vermelho trava o PR de todo mundo. |

## Quando criar e quando rodar

| Momento | Unitário | Integração |
|---|---|---|
| **Criar** | Junto com o código, enquanto a regra é escrita | Assim que os critérios de aceite estão claros, antes de fechar a tarefa |
| **Rodar local** | A cada mudança (watch) | Antes do commit e sempre que mexer em banco, rota ou tela |
| **Rodar no CI** | Todo push e PR para `develop` e `main` | Todo push e PR para `develop` e `main`, depois do unitário |

## Resultado dos testes

- **Onde ver:** aba *Checks* do PR (ou *Actions* do repositório). Cada job mostra o log do pytest/Vitest e, no backend, a cobertura no fim (`--cov-report=term`).
- **Histórico e o que falta testar:** o SonarQube Cloud guarda o resultado e a cobertura de cada análise e mostra as linhas sem teste de cada arquivo ([backend](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-BACKEND), [frontend](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-FRONTEND)).
- **Quem é avisado:** o autor do PR recebe a notificação do GitHub quando um check falha.
- **O que bloqueia o merge:** os checks obrigatórios dos rulesets. *Protect main and develop* exige `lint` e `test` (unitário) no backend e `build` e `unit-tests` no frontend. *Require SonarQube Cloud Quality Gate on develop* exige o check *SonarCloud Code Analysis* para entrar na `develop`. Os demais jobs aparecem no PR e devem estar verdes, mesmo sem bloquear.
- **Cobertura local:** `pytest --cov --cov-report=term-missing` no back; `npm run test:coverage` no front (gera `coverage/`, ignorada pelo git).

## Regras

- PR que muda comportamento traz teste.
- Unitário não acessa banco, rede, Ollama nem backend.
- Integração cria os próprios dados; não depende de seed manual nem de outro teste.
- Ollama (IA) sempre mockado: o CI não tem modelo.
- O nome do teste diz o comportamento: `test_rejects_expired_token`, `it('shows the server message when login fails')`.

## Referências

- [pytest](https://docs.pytest.org/) · [pytest-django](https://pytest-django.readthedocs.io/) · [Testes no Django](https://docs.djangoproject.com/en/5.2/topics/testing/)
- [Vitest](https://vitest.dev/) · [Vue Test Utils](https://test-utils.vuejs.org/) · [MSW](https://mswjs.io/docs/)
- [The Practical Test Pyramid — Martin Fowler](https://martinfowler.com/articles/practical-test-pyramid.html)
