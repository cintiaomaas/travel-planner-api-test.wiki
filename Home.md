<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 Travel Planner — Testes de API</h1><p>Bem-vindo à documentação de testes de API do <strong>Travel Planner</strong>.</p><p>Este projeto tem como objetivo validar a qualidade e o comportamento dos endpoints da aplicação por meio de <strong>testes automatizados de API utilizando Playwright</strong>.</p><p>Esta Wiki reúne os principais artefatos de qualidade produzidos durante o projeto, como casos de teste, análise de riscos, registro de defeitos e resultados das execuções.</p><hr><h2>🎯 Objetivo do projeto</h2><p>Validar os serviços disponibilizados pela API do Travel Planner, verificando respostas, regras de negócio, contratos e comportamentos esperados dos endpoints.</p><p>O projeto contempla:</p><ul><li><p>testes automatizados de API;</p></li><li><p>validação de endpoints;</p></li><li><p>validação de códigos de status HTTP;</p></li><li><p>validação dos dados retornados pela API;</p></li><li><p>cenários de sucesso e falha;</p></li><li><p>validação da especificação OpenAPI;</p></li><li><p>documentação de casos de teste;</p></li><li><p>análise de riscos;</p></li><li><p>registro de defeitos;</p></li><li><p>execução automatizada através do GitHub Actions;</p></li><li><p>publicação dos relatórios no GitHub Pages.</p></li></ul><hr><h2>🛠️ Tecnologias utilizadas</h2>
Tecnologia | Utilização
-- | --
Playwright | Automação dos testes de API
JavaScript | Desenvolvimento dos testes
Node.js | Ambiente de execução
Swagger / OpenAPI | Documentação e validação do contrato da API
GitHub Actions | Execução automatizada dos testes
GitHub Pages | Publicação dos relatórios
GitHub Issues | Registro e acompanhamento de defeitos
GitHub Wiki | Documentação dos testes

<hr><h2>📚 Documentação de testes</h2><p>A Wiki concentra os principais artefatos produzidos durante o processo de testes da API.</p><h3>📋 <a href="https://chatgpt.com/c/Casos-de-Testes">Casos de Testes</a></h3><p>Documentação dos cenários utilizados para validar os endpoints da API, contendo pré-condições, ações, resultados esperados e pós-condições.</p><p>Os casos contemplam cenários de <strong>sucesso e falha</strong>, considerando as regras e possíveis respostas de cada endpoint.</p><h3>⚠️ <a href="https://chatgpt.com/c/Riscos-do-Produto">Riscos do Produto</a></h3><p>Levantamento dos principais riscos identificados durante a análise e execução dos testes da API.</p><hr><h2>🔌 Endpoints testados</h2><p>Os testes automatizados estão organizados por funcionalidade:</p><pre><code class="language-text">tests/
├── auth/
│   └── auth.spec.js
├── currency/
│   └── currency.spec.js
├── openapi/
│   └── openapi.spec.js
└── register/
    └── register.spec.js
</code></pre><p>Atualmente são realizadas validações relacionadas a:</p><ul><li><p>🔐 autenticação;</p></li><li><p>👤 cadastro de usuários;</p></li><li><p>💱 conversão de moedas;</p></li><li><p>📄 especificação OpenAPI.</p></li></ul><p>Essa organização facilita a manutenção dos testes e a identificação dos cenários relacionados a cada funcionalidade.</p><hr><h2>📄 Swagger / OpenAPI</h2><p>O projeto possui o arquivo <code inline="">swagger.json</code>, utilizado como referência para a especificação da API.</p><p>Além dos testes funcionais dos endpoints, a suíte possui testes específicos para validar a especificação <strong>OpenAPI</strong>, contribuindo para garantir a consistência do contrato da API.</p><p>➡️ <a href="https://github.com/cintiaomaas/travel-planner-api-test/blob/main/swagger.json">Visualizar swagger.json</a></p><hr><h2>🔄 Integração Contínua</h2><p>Os testes são executados automaticamente através do <strong>GitHub Actions</strong>.</p><p>O projeto possui workflows responsáveis pela:</p><ul><li><p>execução automatizada dos testes;</p></li><li><p>geração do relatório do Playwright;</p></li><li><p>publicação do relatório através do GitHub Pages.</p></li></ul><p>O relatório é publicado mesmo quando existem testes com falha, permitindo analisar os detalhes da execução e identificar os cenários que apresentaram problemas.</p><p>➡️ <a href="https://github.com/cintiaomaas/travel-planner-api-test/actions">Visualizar GitHub Actions</a></p><hr><h2>📊 Relatório dos testes</h2><p>Os resultados das execuções podem ser consultados através do relatório HTML gerado pelo Playwright e publicado no <strong>GitHub Pages</strong>.</p><p>➡️ <a href="https://cintiaomaas.github.io/travel-planner-api-test/">Visualizar relatório dos testes</a></p><p>O relatório permite acompanhar os testes executados, seus resultados e os detalhes de possíveis falhas encontradas durante a execução.</p><hr><h2>🐛 Registro de defeitos</h2><p>Os problemas identificados durante as validações são registrados através das <strong>Issues do GitHub</strong>, permitindo documentar e acompanhar os defeitos encontrados durante os testes.</p><p>➡️ <a href="https://github.com/cintiaomaas/travel-planner-api-test/issues">Visualizar Issues</a></p><hr><h2>🔗 Links importantes</h2><ul><li><p>🖥️ <a href="https://meu-travel-planner.vercel.app/">Aplicação Travel Planner</a></p></li><li><p>🧪 <a href="https://github.com/cintiaomaas/travel-planner-api-test">Repositório de Testes de API</a></p></li><li><p>📄 <a href="https://github.com/cintiaomaas/travel-planner-api-test/blob/main/swagger.json">Swagger / OpenAPI</a></p></li><li><p>📊 <a href="https://cintiaomaas.github.io/travel-planner-api-test/">Relatório Playwright</a></p></li><li><p>🐛 <a href="https://github.com/cintiaomaas/travel-planner-api-test/issues">Issues</a></p></li><li><p>⚙️ <a href="https://github.com/cintiaomaas/travel-planner-api-test/actions">GitHub Actions</a></p></li></ul></body></html><!--EndFragment-->
</body>
</html># 🧪 Travel Planner — Testes de API

Bem-vindo à documentação de testes de API do **Travel Planner**.

Este projeto tem como objetivo validar a qualidade e o comportamento dos endpoints da aplicação por meio de **testes automatizados de API utilizando Playwright**.

Esta Wiki reúne os principais artefatos de qualidade produzidos durante o projeto, como casos de teste, análise de riscos, registro de defeitos e resultados das execuções.

---

## 🎯 Objetivo do projeto

Validar os serviços disponibilizados pela API do Travel Planner, verificando respostas, regras de negócio, contratos e comportamentos esperados dos endpoints.

O projeto contempla:

* testes automatizados de API;
* validação de endpoints;
* validação de códigos de status HTTP;
* validação dos dados retornados pela API;
* cenários de sucesso e falha;
* validação da especificação OpenAPI;
* documentação de casos de teste;
* análise de riscos;
* registro de defeitos;
* execução automatizada através do GitHub Actions;
* publicação dos relatórios no GitHub Pages.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia        | Utilização                                  |
| ----------------- | ------------------------------------------- |
| Playwright        | Automação dos testes de API                 |
| JavaScript        | Desenvolvimento dos testes                  |
| Node.js           | Ambiente de execução                        |
| Swagger / OpenAPI | Documentação e validação do contrato da API |
| GitHub Actions    | Execução automatizada dos testes            |
| GitHub Pages      | Publicação dos relatórios                   |
| GitHub Issues     | Registro e acompanhamento de defeitos       |
| GitHub Wiki       | Documentação dos testes                     |

---

## 📚 Documentação de testes

A Wiki concentra os principais artefatos produzidos durante o processo de testes da API.

### 📋 [[Casos de Testes](https://chatgpt.com/c/Casos-de-Testes)](Casos-de-Testes)

Documentação dos cenários utilizados para validar os endpoints da API, contendo pré-condições, ações, resultados esperados e pós-condições.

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

Essa organização facilita a manutenção dos testes e a identificação dos cenários relacionados a cada funcionalidade.

---

## 📄 Swagger / OpenAPI

O projeto possui o arquivo `swagger.json`, utilizado como referência para a especificação da API.

Além dos testes funcionais dos endpoints, a suíte possui testes específicos para validar a especificação **OpenAPI**, contribuindo para garantir a consistência do contrato da API.

➡️ [[Visualizar swagger.json](https://github.com/cintiaomaas/travel-planner-api-test/blob/main/swagger.json)](https://github.com/cintiaomaas/travel-planner-api-test/blob/main/swagger.json)

---

## 🔄 Integração Contínua

Os testes são executados automaticamente através do **GitHub Actions**.

O projeto possui workflows responsáveis pela:

* execução automatizada dos testes;
* geração do relatório do Playwright;
* publicação do relatório através do GitHub Pages.

O relatório é publicado mesmo quando existem testes com falha, permitindo analisar os detalhes da execução e identificar os cenários que apresentaram problemas.

➡️ [[Visualizar GitHub Actions](https://github.com/cintiaomaas/travel-planner-api-test/actions)](https://github.com/cintiaomaas/travel-planner-api-test/actions)

---

## 📊 Relatório dos testes

Os resultados das execuções podem ser consultados através do relatório HTML gerado pelo Playwright e publicado no **GitHub Pages**.

➡️ [[Visualizar relatório dos testes](https://cintiaomaas.github.io/travel-planner-api-test/)](https://cintiaomaas.github.io/travel-planner-api-test/)

O relatório permite acompanhar os testes executados, seus resultados e os detalhes de possíveis falhas encontradas durante a execução.

---

## 🐛 Registro de defeitos

Os problemas identificados durante as validações são registrados através das **Issues do GitHub**, permitindo documentar e acompanhar os defeitos encontrados durante os testes.

➡️ [[Visualizar Issues](https://github.com/cintiaomaas/travel-planner-api-test/issues)](https://github.com/cintiaomaas/travel-planner-api-test/issues)

---

## 🔗 Links importantes

* 🖥️ [[Aplicação Travel Planner](https://meu-travel-planner.vercel.app/)](https://meu-travel-planner.vercel.app/)
* 🧪 [[Repositório de Testes de API](https://github.com/cintiaomaas/travel-planner-api-test)](https://github.com/cintiaomaas/travel-planner-api-test)
* 📄 [[Swagger / OpenAPI](https://github.com/cintiaomaas/travel-planner-api-test/blob/main/swagger.json)](https://github.com/cintiaomaas/travel-planner-api-test/blob/main/swagger.json)
* 📊 [[Relatório Playwright](https://cintiaomaas.github.io/travel-planner-api-test/)](https://cintiaomaas.github.io/travel-planner-api-test/)
* 🐛 [[Issues](https://github.com/cintiaomaas/travel-planner-api-test/issues)](https://github.com/cintiaomaas/travel-planner-api-test/issues)
* ⚙️ [[GitHub Actions](https://github.com/cintiaomaas/travel-planner-api-test/actions)](https://github.com/cintiaomaas/travel-planner-api-test/actions)