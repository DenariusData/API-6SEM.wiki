# Testes de integração

Testam **as peças funcionando juntas**, com o mínimo de mock.

| | O que é real | O que é mock |
|---|---|---|
| Backend | request HTTP → view → service → ORM → PostgreSQL (migrations, triggers, `pgvector`) | Ollama (IA) |
| Frontend | tela → `fetch` → rede → tela atualizada | a API, respondida pelo MSW |

> Não usamos Playwright nem navegador real: o frontend roda em jsdom e a rede é interceptada pelo MSW.

## O que testar

Cada **critério de aceite** da tarefa no Jira vira pelo menos um teste. Para cada fluxo, cubra:

- o caminho feliz (status certo, dado gravado ou tela atualizada);
- cada erro que o usuário pode ver: 400 (dado inválido), 401 (sem login), 403/404 (sem permissão), 415 (formato), 503 (IA fora);
- a regra por papel (Engenharia, Qualidade, Administrador) quando a rota depende disso;
- o efeito colateral: histórico, log de auditoria, registro da pergunta.

Não repita aqui o que o unitário já cobre em detalhe (cada formato de data, cada mensagem): a integração prova que o fluxo funciona de ponta a ponta.

### Anatomia de um caso de teste

| | Exemplo (login com senha errada) |
|---|---|
| **Critério de aceite** | Usuário com senha errada não entra |
| **Dado** | Usuário criado no `setUpTestData` |
| **Quando** | `POST /api/auth/login/` com a senha errada |
| **Então** | Status 401 |

O código desse caso está em [Escrever](#escrever), logo abaixo.

---

## Backend — pytest + PostgreSQL

| | |
|---|---|
| Pasta | `tests/integration/` |
| Arquivo | `test_<funcionalidade>.py` |
| Precisa | Docker |
| Base | `django.test.TestCase` + `django.test.Client` |

### Preparar (uma vez)

1. Suba os bancos:

   ```bash
   docker compose up -d
   ```

   | Serviço | Porta local | Banco no Django |
   |---|---|---|
   | `postgres` (pgvector) | 5434 | `default` |
   | `credenciais-postgres` | 5433 | `credenciais_db` |

2. Crie o `.env` e preencha usuário e senha dos dois bancos com os valores de `POSTGRES_USER` / `POSTGRES_PASSWORD` de cada serviço no `docker-compose.yml`:

   ```bash
   cp .env.example .env
   ```

   ```env
   DEFAULT_DB_USER=
   DEFAULT_DB_PASSWORD=
   CREDENCIAIS_DB_USER=
   CREDENCIAIS_DB_PASSWORD=
   ```

   Nome, host e porta já têm padrão no `api/settings.py`.

### Rodar

```bash
pytest tests/integration                   # tudo
pytest tests/integration/test_auth.py      # um arquivo
pytest tests/integration -k login          # só testes com "login" no nome
```

O Django cria bancos próprios para o teste (`test_rag` e `test_credenciais`), aplica as migrations, roda e apaga tudo no fim. Seus dados locais não são tocados.

### Escrever

```python
import json

from django.test import Client, TestCase

from core_api.services.auth.autenticacao import AuthService
from credenciais.models import Papel


class LoginTest(TestCase):
    # o login lê o banco isolado de credenciais: libera os dois bancos
    databases = {"default", "credenciais_db"}

    @classmethod
    def setUpTestData(cls):
        # o banco de teste nasce vazio: o teste cria o que precisa
        AuthService.create_user(
            {
                "email": "admin@akaer.com.br",
                "password": "test-pass-123",
                "name": "Admin",
                "role": Papel.ADMINISTRADOR,
            }
        )

    def login(self, email, password):
        return Client().post(
            "/api/auth/login/",
            data=json.dumps({"email": email, "password": password}),
            content_type="application/json",
        )

    def test_returns_token_for_valid_credentials(self):
        response = self.login("admin@akaer.com.br", "test-pass-123")

        self.assertEqual(response.status_code, 200)
        self.assertIn("token", response.json())

    def test_rejects_wrong_password(self):
        response = self.login("admin@akaer.com.br", "wrong-pass")

        self.assertEqual(response.status_code, 401)
```

- Use `databases = {"default", "credenciais_db"}` sempre que o fluxo passar por usuário ou login. Sem isso, o Django bloqueia a query no segundo banco.
- Crie os dados em `setUpTestData`. Nunca dependa de seed manual nem de outro teste.
- O `TestCase` desfaz tudo no fim de cada teste. Use `TransactionTestCase` só se o código precisar de commit de verdade, como em `test_aprovar_devolver.py`, porque é bem mais lento.
- Para a IA: `@patch("core_api.services.rag.pergunta.perguntar_ia", return_value="...")`.
- Helper compartilhado entre arquivos: importe de `tests.integration.<arquivo>` (ex.: `from tests.integration.test_documento import _documento_valido`).
- Várias entradas no mesmo teste: `with self.subTest(campo=...)` mostra qual delas falhou.

### Testes existentes

| Arquivo | Testes | O que cobre |
|---|---|---|
| `test_auth.py` | 16 | Login por papel, credenciais inválidas, domínio recusado, perfil vindo do token |
| `test_dados_pessoais.py` | 35 | Edição dos dados pessoais e confirmação de e-mail (S2-49) |
| `test_upload.py` | 42 | Upload que grava o documento e opções dos selects do formulário (S2-32) |
| `test_documento.py` | 11 | Tabelas e regras do banco de negócio (AKA-14); nenhum dado pessoal nesse banco (AKA-11) |
| `test_validacao.py` | 17 | Fluxo de validação: histórico só de inserção, regra do Confidencial, regra do Administrador, migration (S2-33) |
| `test_aprovar_devolver.py` | 27 | Aprovar e devolver documento (S2-34) |
| `test_consulta_documentos.py` | 35 | Fila de pendentes, meus documentos e detalhe (S2-35) |
| `test_reenviar.py` | 35 | Reenvio do documento devolvido (S2-36) |
| `test_processamento.py` | 23 | Processamento do documento aprovado para a IA (AKA-62 / S2-38) |
| `test_busca_vetorial.py` | 18 | Busca da IA só em documentos disponíveis (AKA-51 / S2-37) |
| `test_pergunta.py` | 19 | Pergunta à IA: resposta com fontes, pt-BR/en, registro da pergunta (IA mockada) |
| `test_visualizacao.py` | 25 | Visualização segura: página como imagem, permissão, marca d'água, log de acesso, formato (AKA-48 / S2-43) |
| `test_log_auditoria.py` | 20 | Log de auditoria gravado automaticamente (AKA-31) |

---

## Frontend — Vitest + MSW

| | |
|---|---|
| Pasta | `tests/integration/` |
| Arquivo | `<fluxo>.spec.js` |
| Precisa | Só `npm install`. O backend **não** precisa estar rodando |
| Ambiente | jsdom (o MSW não intercepta o `fetch` próprio do happy-dom) |
| Config | projeto `integration` no `vite.config.js` |

### Como funciona

- `tests/integration/server.js` cria o servidor MSW e exporta `API` (`http://localhost:8000/api`).
- `tests/integration/setup.js` liga o MSW antes dos testes e limpa os handlers e o `localStorage` depois de cada teste.
- Request sem handler **derruba o teste**: o MSW avisa `intercepted a request without a matching request handler` e o `fetch` falha. Assim você descobre uma chamada de API que esqueceu de prever.

### Rodar

```bash
npm run test:integration                       # tudo
npx vitest --project integration               # watch
npx vitest run --project integration login     # só arquivos com "login" no nome
```

### Escrever

Cada teste declara a resposta da API com `server.use(...)`:

```js
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { mount } from '@vue/test-utils';
import { http, HttpResponse } from 'msw';
import DashboardView from '@/components/DashboardView.vue';
import { API, server } from './server';

const USER = { name: 'Test User', role: 'Engenharia', allowed_menus: ['AI Command Assistant'] };

const ask = async (question) => {
  const wrapper = mount(DashboardView, { props: { currentUser: USER } });
  await wrapper.find('.ai-input').setValue(question);
  await wrapper.find('.btn-send-ai').trigger('click');
  return wrapper;
};

describe('AI question', () => {
  beforeEach(() => localStorage.setItem('akaer_token', 'test-jwt'));

  it('shows a warning when the AI service is down', async () => {
    server.use(http.post(`${API}/perguntas/`, () => HttpResponse.json({}, { status: 503 })));

    const wrapper = await ask('How to mark the cargo?');

    await vi.waitFor(() =>
      expect(wrapper.text()).toContain('O serviço de IA está indisponível no momento')
    );
  });

  it('fires session-expired when the API returns 401', async () => {
    const onExpired = vi.fn();
    window.addEventListener('session-expired', onExpired);
    server.use(http.post(`${API}/perguntas/`, () => HttpResponse.json({}, { status: 401 })));

    await ask('How to mark the cargo?');

    await vi.waitFor(() => expect(onExpired).toHaveBeenCalledOnce());
    window.removeEventListener('session-expired', onExpired);
  });
});
```

- Use `vi.waitFor(...)` para esperar a tela reagir à resposta.
- O 401 não é evento do componente: o `src/services/api.js` dispara `session-expired` no `window`. Escute lá.
- Para conferir o que a tela enviou, capture no handler: `async ({ request }) => { body = await request.json(); return HttpResponse.json(...) }`.
- Mudou o formato de uma resposta no backend? Atualize o handler do MSW aqui no mesmo ciclo: nada confere isso sozinho.

### Testes existentes

| Arquivo | Testes | O que cobre |
|---|---|---|
| `login.spec.js` | 2 | `App.vue` inteiro: login → token salvo → termos → painel; credenciais recusadas mantêm a tela de login |
| `pergunta.spec.js` | 3 | Pergunta autenticada com resposta e fontes; IA fora do ar (503); 401 apaga o token e dispara `session-expired` |

---

## No CI

Em todo push e PR para `develop` e `main`:

| Repositório | Jobs |
|---|---|
| Backend | `lint` → `test` (unitário) → `integration-tests` |
| Frontend | `lint` → `build` e `unit-tests` → `integration-tests` |

No backend, o job `integration-tests` sobe os dois PostgreSQL como `services` do GitHub Actions. Os comandos são os mesmos desta página: se o CI quebrar, rode o mesmo comando local.

## Deu erro?

| Mensagem | Causa | O que fazer |
|---|---|---|
| `connection refused` na porta 5434 ou 5433 | Bancos fora do ar | `docker compose up -d` |
| `fe_sendauth: no password supplied` | `.env` sem usuário/senha do banco | Preencha `*_DB_USER` e `*_DB_PASSWORD` |
| `Database queries to 'credenciais_db' are not allowed in this test` | Faltou `databases` na classe | `databases = {"default", "credenciais_db"}` |
| `intercepted a request without a matching request handler` + `fetch failed` | Request sem handler no MSW | Adicione `server.use(http.<metodo>(...))` para essa rota |
