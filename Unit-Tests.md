# Testes unitários

Testam **uma peça sozinha**: função, service, decorator ou componente Vue. Tudo que é externo (banco, rede, Ollama, backend) vira mock. Rodam em menos de 1 s e não precisam de Docker.

> Se o teste precisa de banco ou de outro serviço de verdade, ele não é unitário. Vá para [[Testes de integração|Integration-Tests]].

## O que testar

| | Testa | Não testa |
|---|---|---|
| Backend | Regra de negócio, permissão e papel (`require_role`), autenticação (JWT), roteamento entre bancos, cálculos e formatações, services com a parte externa mockada | O próprio Django/ORM, getter simples, migration (fica na integração), scripts de `management/` |
| Frontend | Componente que recebe dado do usuário ou de props: validação, mensagem de erro, renderização condicional, evento emitido | CSS e layout, biblioteca de terceiros, chamada real à API (fica na integração) |

Para cada unidade, cubra **o caminho feliz e os erros**: campo vazio, token inválido, resposta de erro da API, sem permissão.

**Como saber o que ainda falta testar:** o SonarQube Cloud analisa todo PR e marca as linhas e condições do código novo que nenhum teste executa. Abra o check *SonarCloud Code Analysis* do PR e escreva teste para as que têm regra. O merge na `develop` só libera com o Quality Gate verde (pelo menos 80% de cobertura no código novo). Passo a passo em [[Fluxo do dev|Home#fluxo-do-dev]].

---

## Backend — pytest

| | |
|---|---|
| Pasta | `tests/unit/` |
| Arquivo | `test_<modulo>.py` |
| Ferramentas | pytest, pytest-django, pytest-cov (`requirements-dev.txt`) |
| Config | `[tool.pytest.ini_options]` no `pyproject.toml` |

### Preparar (uma vez)

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
```

### Rodar

```bash
pytest tests/unit                                  # tudo
pytest tests/unit/test_jwt_auth.py                 # um arquivo
pytest tests/unit -k expired                       # só testes com "expired" no nome
pytest tests/unit --cov --cov-report=term-missing  # cobertura + linhas sem teste
```

### Escrever

Arrange → Act → Assert, um comportamento por teste:

```python
from unittest.mock import patch

import pytest

from core_api.services.rag import pergunta
from core_api.services.rag.pergunta import formatar_paginas, responder_pergunta


@pytest.mark.parametrize("start, end, expected", [(7, 7, "7"), (42, 43, "42-43")])
def test_formats_page_range(start, end, expected):
    assert formatar_paginas(start, end) == expected


def test_does_not_call_ai_without_relevant_chunks():
    # Arrange: troca a busca vetorial e a IA por mocks
    with (
        patch.object(pergunta, "buscar_trechos", return_value=[]),
        patch.object(pergunta, "perguntar_ia") as ai,
    ):
        # Act
        result = responder_pergunta("How to mark the cargo?", idioma="en")

    # Assert
    assert result["encontrou"] is False
    ai.assert_not_called()
```

- Faça o patch **no módulo que usa** a função (`patch.object(pergunta, "buscar_trechos")`), não onde ela foi definida.
- Mesmo caso com entradas diferentes: `@pytest.mark.parametrize` em vez de copiar o teste.
- View ou decorator: monte o request com `django.test.RequestFactory`, sem subir servidor.

### Testes existentes

| Arquivo | Testes | O que cobre |
|---|---|---|
| `test_jwt_auth.py` | 8 | Gera e valida o JWT; recusa token expirado ou assinado com outra chave; `require_auth` e `require_role` |
| `test_db_router.py` | 10 | Leitura, escrita e migrations vão para o banco certo (`default` × `credenciais_db`); bloqueia relação entre os dois |
| `test_cors_middleware.py` | 2 | Cabeçalhos CORS e preflight `OPTIONS` |
| `test_pergunta_service.py` | 9 | Filtro por similaridade, montagem das fontes, "não encontrei" em pt-BR/en, erro do Ollama vira `ErroIA` |

---

## Frontend — Vitest

| | |
|---|---|
| Pasta | `tests/unit/` |
| Arquivo | `<Componente>.spec.js` |
| Ferramentas | Vitest 5, @vue/test-utils, happy-dom |
| Node | 22.12+ (exigido pelo Vitest 5) |
| Config | projeto `unit` no `vite.config.js` |

### Preparar (uma vez)

```bash
npm install
```

### Rodar

```bash
npm run test:unit                          # tudo, uma vez
npx vitest --project unit                  # watch: reroda ao salvar
npx vitest run --project unit LoginView    # só arquivos com "LoginView" no nome
npm run test:coverage                      # cobertura de src/
```

### Escrever

```js
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { flushPromises, mount } from '@vue/test-utils';
import LoginView from '@/components/LoginView.vue';

const submit = async (wrapper, email, password) => {
  await wrapper.find('#engineerId').setValue(email);
  await wrapper.find('#password').setValue(password);
  await wrapper.find('form').trigger('submit');
  await flushPromises();
};

describe('LoginView', () => {
  let fetchMock;

  beforeEach(() => {
    fetchMock = vi.fn();
    vi.stubGlobal('fetch', fetchMock); // nenhuma request sai do teste
  });

  afterEach(() => vi.unstubAllGlobals());

  it('asks for the password without calling the API', async () => {
    const wrapper = mount(LoginView);

    await submit(wrapper, 'eng@akaer.com.br', '');

    expect(wrapper.find('.alert-error').text()).toContain('informe a senha');
    expect(fetchMock).not.toHaveBeenCalled();
  });

  it('shows the server message when login fails', async () => {
    // devolva um Response de verdade: o services/api.js lê status e json()
    fetchMock.mockResolvedValue(
      new Response(JSON.stringify({ detail: 'Usuário bloqueado.' }), { status: 403 })
    );
    const wrapper = mount(LoginView);

    await submit(wrapper, 'eng@akaer.com.br', 'any-pass');

    expect(wrapper.find('.alert-error').text()).toBe('Usuário bloqueado.');
  });
});
```

- Mock de `fetch` devolve **`new Response(...)`**. Um objeto parcial (`{ ok, json }`) quebra no `src/services/api.js`, que lê `status`.
- Teste o que o usuário vê: texto, atributo, evento (`wrapper.emitted('accept')`). Não leia estado interno.
- Depois de clique ou submit: `await flushPromises()`.
- `vi.unstubAllGlobals()` no `afterEach`, senão o mock vaza para o próximo teste.

### Testes existentes

| Arquivo | Testes | O que cobre |
|---|---|---|
| `LoginView.spec.js` | 6 | E-mail e senha vazios, mostrar/ocultar senha, e-mail normalizado no corpo, mensagem de erro do servidor, falha de conexão |
| `TermsView.spec.js` | 2 | Emite `accept` e `decline` nos botões |

---

## Dicas para ampliar

- Dado repetido vira helper no topo do arquivo (`submit(...)`, `trecho(similaridade)`), não copia e cola.
- Mesma regra com várias entradas: `@pytest.mark.parametrize` no back, `it.each` no front.
- Um comportamento por teste. Se o nome precisa de "e", provavelmente são dois testes.
- Depure com `assert`/`expect` e mensagens claras, não com `print` ou `console.log`.
- Cobertura baixa num arquivo? Rode com `--cov-report=term-missing` (back) ou `npm run test:coverage` (front) e escreva testes para as linhas listadas.

---

## Pronto para o PR?

- [ ] O teste falha sem a sua mudança e passa com ela
- [ ] Nenhum acesso a banco, rede ou backend real
- [ ] `pytest tests/unit` / `npm run test:unit` verde na sua máquina

## Deu erro?

| Mensagem | Causa | O que fazer |
|---|---|---|
| `RuntimeError: Database access not allowed, use the "django_db" mark...` | O teste unitário tocou no ORM | Mocke a consulta ou mova o teste para `tests/integration` |
| O mock não pegou e a função real rodou | Patch no módulo errado | Faça o patch onde a função é **usada** |
| `Cannot read properties of undefined` vindo do `api.js` | Mock de `fetch` sem `status` | Use `new Response(JSON.stringify(body), { status })` |
| Vitest não inicia | Node abaixo de 22.12 | `node -v`; atualize o Node |
