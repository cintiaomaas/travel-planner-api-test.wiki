<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 Travel Planner — Testes de API</h1><p>Bem-vindo à documentação de testes de API do <strong>Travel Planner</strong>.</p><p>Este projeto tem como objetivo validar a qualidade e o comportamento dos endpoints da aplicação Travel Planner por meio de <strong>testes automatizados de API utilizando Playwright</strong>.</p><p>A documentação desta Wiki reúne os principais artefatos de qualidade produzidos durante o projeto, incluindo casos de teste, análise de riscos e informações relacionadas às validações realizadas.</p><hr><h2>🎯 Objetivo do projeto</h2><p>Garantir a qualidade dos serviços disponibilizados pela API do Travel Planner, validando respostas, regras de negócio, contratos e comportamentos esperados dos endpoints.</p><p>O projeto contempla:</p><ul><li><p>testes automatizados de API;</p></li><li><p>validação de endpoints;</p></li><li><p>validação de códigos de status HTTP;</p></li><li><p>validação dos dados retornados pela API;</p></li><li><p>validação de cenários de sucesso e falha;</p></li><li><p>validação da especificação OpenAPI;</p></li><li><p>documentação de casos de teste;</p></li><li><p>análise de riscos;</p></li><li><p>execução automatizada através do GitHub Actions;</p></li><li><p>publicação dos relatórios de execução no GitHub Pages.</p></li></ul><hr><h2>🛠 Tecnologias utilizadas</h2>

| Tecnologia        | Utilização                      |
| ----------------- | ------------------------------- |
| Playwright        | Automação dos testes de API     |
| JavaScript        | Desenvolvimento dos testes      |
| Node.js           | Ambiente de execução            |
| Swagger / OpenAPI | Documentação e validação da API |
| GitHub Actions    | Integração contínua             |
| GitHub Pages      | Publicação dos relatórios       |
| GitHub Wiki       | Documentação dos testes         |

<hr><h2>📚 Documentação de testes</h2><p>A Wiki concentra os principais artefatos produzidos durante o processo de testes da API.</p><h3>📋 <a href="https://chatgpt.com/c/Casos-de-Testes">Casos de Testes</a></h3><p>Documentação dos cenários de teste utilizados para validar os endpoints da API, contendo pré-condições, ações, resultados esperados e pós-condições.</p><p>Os casos contemplam cenários de <strong>sucesso e falha</strong>, considerando as regras e possíveis respostas de cada endpoint.</p><h3>⚠️ <a href="https://chatgpt.com/c/Riscos-do-Produto">Riscos do Produto</a></h3><p>Levantamento dos principais riscos identificados durante a análise e execução dos testes da API.</p><hr><h2>🔌 Endpoints testados</h2><p>Os testes automatizados estão organizados por funcionalidade:</p><pre><code class="language-text">tests/
├── auth/
│   └── auth.spec.js
├── currency/
│   └── currency.spec.js
├── openapi/
│   └── openapi.spec.js
└── register/
    └── register.spec.js
</code></pre><p>Atualmente são realizadas validações relacionadas a:</p><ul><li><p>🔐 autenticação;</p></li><li><p>👤 cadastro de usuários;</p></li><li><p>💱 conversão de moedas;</p></li><li><p>📄 especificação OpenAPI.</p></li></ul><p>Essa separação facilita a manutenção dos testes e permite identificar rapidamente os cenários relacionados a cada funcionalidade da API.</p><hr><h2>📄 Swagger / OpenAPI</h2><p>O projeto possui o arquivo <code inline="">swagger.json</code>, utilizado como referência da especificação da API.</p><p>Além dos testes funcionais dos endpoints, a suíte possui testes específicos para validar a especificação <strong>OpenAPI</strong>, ajudando a garantir que o contrato da API permaneça consistente.</p><hr><h2>▶️ Executando os testes</h2><p>Para executar todos os testes:</p><pre><code class="language-bash">npm test
</code></pre><p>Para visualizar o relatório HTML gerado pelo Playwright:</p><pre><code class="language-bash">npm run test:report
</code></pre><p>A URL utilizada pelos testes pode ser configurada através da variável de ambiente:</p><pre><code class="language-env">API_BASE_URL=http://localhost:3000
</code></pre><p>Dessa forma, a mesma suíte pode ser executada apontando para diferentes ambientes.</p><p>Para informações completas sobre instalação e configuração, consulte o <a href="https://github.com/cintiaomaas/travel-planner-api-test#readme">README do projeto</a>.</p><hr><h2>🔄 Integração Contínua</h2><p>Os testes são executados automaticamente através do <strong>GitHub Actions</strong>.</p><p>O projeto possui workflows responsáveis pela:</p><ul><li><p>execução automatizada dos testes;</p></li><li><p>geração do relatório do Playwright;</p></li><li><p>publicação do relatório através do GitHub Pages.</p></li></ul><p>O relatório é publicado mesmo quando existem testes com falha, permitindo analisar os detalhes da execução e identificar os cenários que apresentaram problemas.</p><hr><h2>📊 Relatório dos testes</h2><p>Os resultados das execuções podem ser consultados através do relatório HTML gerado pelo Playwright e publicado no GitHub Pages.</p><p>➡️ <a href="https://cintiaomaas.github.io/travel-planner-api-test/">Visualizar relatório dos testes</a></p><p>O relatório facilita a análise das execuções, apresentando os testes executados, resultados e detalhes das possíveis falhas encontradas.</p><hr><h2>🐛 Registro de defeitos</h2><p>Problemas identificados durante as validações podem ser registrados através das <strong>Issues do GitHub</strong>, permitindo documentar e acompanhar os defeitos encontrados durante o processo de testes.</p><p>➡️ <a href="https://github.com/cintiaomaas/travel-planner-api-test/issues">Visualizar Issues</a></p><hr><h2>🔗 Links importantes</h2><ul><li><p>🖥️ <a href="https://meu-travel-planner.vercel.app/">Aplicação Travel Planner</a></p></li><li><p>🧪 <a href="https://github.com/cintiaomaas/travel-planner-api-test">Repositório de Testes de API</a></p></li><li><p>📊 <a href="https://cintiaomaas.github.io/travel-planner-api-test/">Relatório Playwright</a></p></li><li><p>🐛 <a href="https://github.com/cintiaomaas/travel-planner-api-test/issues">Issues</a></p></li><li><p>⚙️ <a href="https://github.com/cintiaomaas/travel-planner-api-test/actions">GitHub Actions</a></p></li></ul><hr><h2>👩‍💻 Sobre o projeto</h2><p>Este projeto foi desenvolvido com foco na aplicação prática de <strong>testes de API</strong>, abrangendo desde a análise da documentação e criação dos cenários até a automação, integração contínua e publicação dos resultados.</p><p>O objetivo é demonstrar uma abordagem estruturada de qualidade, combinando documentação, automação e análise dos resultados dos testes.</p></body></html><!--EndFragment-->
</body>
</html> 🧪 Travel Planner — Testes de API

Bem-vindo à documentação de testes de API do **Travel Planner**.

Este projeto tem como objetivo validar a qualidade e o comportamento dos endpoints da aplicação Travel Planner por meio de **testes automatizados de API utilizando Playwright**.

A documentação desta Wiki reúne os principais artefatos de qualidade produzidos durante o projeto, incluindo casos de teste, análise de riscos e informações relacionadas às validações realizadas.

---

## 🎯 Objetivo do projeto

Garantir a qualidade dos serviços disponibilizados pela API do Travel Planner, validando respostas, regras de negócio, contratos e comportamentos esperados dos endpoints.

O projeto contempla:

* testes automatizados de API;
* validação de endpoints;
* validação de códigos de status HTTP;
* validação dos dados retornados pela API;
* validação de cenários de sucesso e falha;
* validação da especificação OpenAPI;
* documentação de casos de teste;
* análise de riscos;
* execução automatizada através do GitHub Actions;
* publicação dos relatórios de execução no GitHub Pages.

---

## 🛠 Tecnologias utilizadas

| Tecnologia        | Utilização                      |
| ----------------- | ------------------------------- |
| Playwright        | Automação dos testes de API     |
| JavaScript        | Desenvolvimento dos testes      |
| Node.js           | Ambiente de execução            |
| Swagger / OpenAPI | Documentação e validação da API |
| GitHub Actions    | Integração contínua             |
| GitHub Pages      | Publicação dos relatórios       |
| GitHub Wiki       | Documentação dos testes         |

---

## 📚 Documentação de testes

A Wiki concentra os principais artefatos produzidos durante o processo de testes da API.

### 📋 [[Casos de Testes](https://chatgpt.com/c/Casos-de-Testes)](Casos-de-Testes)

Documentação dos cenários de teste utilizados para validar os endpoints da API, contendo pré-condições, ações, resultados esperados e pós-condições.

Os casos contemplam cenários de **sucesso e falha**, considerando as regras e possíveis respostas de cada endpoint.

### ⚠️ [[Riscos do Produto](https://chatgpt.com/c/Riscos-do-Produto)](Riscos-do-Produto)

Levantamento dos principais riscos identificados durante a análise e execução dos testes da API.

---

## 🔌 Endpoints testados

Os testes automatizados estão organizados por funcionalidade:

```text
tests/
├── auth/
│   └── auth.spec.js
├── currency/
│   └── currency.spec.js
├── openapi/
│   └── openapi.spec.js
└── register/
    └── register.spec.js
```

Atualmente são realizadas validações relacionadas a:

* 🔐 autenticação;
* 👤 cadastro de usuários;
* 💱 conversão de moedas;
* 📄 especificação OpenAPI.

Essa separação facilita a manutenção dos testes e permite identificar rapidamente os cenários relacionados a cada funcionalidade da API.

---

## 📄 Swagger / OpenAPI

O projeto possui o arquivo `swagger.json`, utilizado como referência da especificação da API.

Além dos testes funcionais dos endpoints, a suíte possui testes específicos para validar a especificação **OpenAPI**, ajudando a garantir que o contrato da API permaneça consistente.

---

## ▶️ Executando os testes

Para executar todos os testes:

```bash
npm test
```

Para visualizar o relatório HTML gerado pelo Playwright:

```bash
npm run test:report
```

A URL utilizada pelos testes pode ser configurada através da variável de ambiente:

```env
API_BASE_URL=http://localhost:3000
```

Dessa forma, a mesma suíte pode ser executada apontando para diferentes ambientes.

Para informações completas sobre instalação e configuração, consulte o [[README do projeto](https://github.com/cintiaomaas/travel-planner-api-test#readme)](https://github.com/cintiaomaas/travel-planner-api-test#readme).

---

## 🔄 Integração Contínua

Os testes são executados automaticamente através do **GitHub Actions**.

O projeto possui workflows responsáveis pela:

* execução automatizada dos testes;
* geração do relatório do Playwright;
* publicação do relatório através do GitHub Pages.

O relatório é publicado mesmo quando existem testes com falha, permitindo analisar os detalhes da execução e identificar os cenários que apresentaram problemas.

---

## 📊 Relatório dos testes

Os resultados das execuções podem ser consultados através do relatório HTML gerado pelo Playwright e publicado no GitHub Pages.

➡️ [[Visualizar relatório dos testes](https://cintiaomaas.github.io/travel-planner-api-test/)](https://cintiaomaas.github.io/travel-planner-api-test/)

O relatório facilita a análise das execuções, apresentando os testes executados, resultados e detalhes das possíveis falhas encontradas.

---

## 🐛 Registro de defeitos

Problemas identificados durante as validações podem ser registrados através das **Issues do GitHub**, permitindo documentar e acompanhar os defeitos encontrados durante o processo de testes.

➡️ [[Visualizar Issues](https://github.com/cintiaomaas/travel-planner-api-test/issues)](https://github.com/cintiaomaas/travel-planner-api-test/issues)

---

## 🔗 Links importantes

* 🖥️ [[Aplicação Travel Planner](https://meu-travel-planner.vercel.app/)](https://meu-travel-planner.vercel.app/)
* 🧪 [[Repositório de Testes de API](https://github.com/cintiaomaas/travel-planner-api-test)](https://github.com/cintiaomaas/travel-planner-api-test)
* 📊 [[Relatório Playwright](https://cintiaomaas.github.io/travel-planner-api-test/)](https://cintiaomaas.github.io/travel-planner-api-test/)
* 🐛 [[Issues](https://github.com/cintiaomaas/travel-planner-api-test/issues)](https://github.com/cintiaomaas/travel-planner-api-test/issues)
* ⚙️ [[GitHub Actions](https://github.com/cintiaomaas/travel-planner-api-test/actions)](https://github.com/cintiaomaas/travel-planner-api-test/actions)

---

## 👩‍💻 Sobre o projeto

Este projeto foi desenvolvido com foco na aplicação prática de **testes de API**, abrangendo desde a análise da documentação e criação dos cenários até a automação, integração contínua e publicação dos resultados.

O objetivo é demonstrar uma abordagem estruturada de qualidade, combinando documentação, automação e análise dos resultados dos testes.
