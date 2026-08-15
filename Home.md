# 🧪 Travel Planner — Testes de API

Bem-vindo à documentação de testes de API do **Travel Planner**.

Este projeto tem como objetivo validar a qualidade e o comportamento dos endpoints da aplicação por meio de **testes automatizados de API utilizando Playwright**.

Esta Wiki reúne os principais artefatos de qualidade produzidos durante o projeto, como casos de teste, análise de riscos, registro de defeitos e resultados das execuções.

---

## 🎯 Objetivo do projeto

Validar os serviços disponibilizados pela API do Travel Planner, verificando respostas, regras de negócio, contratos e comportamentos esperados dos endpoints.

O projeto contempla:

- testes automatizados de API;
- validação de endpoints;
- validação de códigos de status HTTP;
- validação dos dados retornados pela API;
- cenários de sucesso e falha;
- validação da especificação OpenAPI;
- documentação de casos de teste;
- análise de riscos;
- registro de defeitos;
- execução automatizada através do GitHub Actions;
- publicação dos relatórios no GitHub Pages.

---
## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Playwright | Automação dos testes de API |
| JavaScript | Desenvolvimento dos testes |
| Node.js | Ambiente de execução |
| Swagger / OpenAPI | Documentação e validação do contrato da API |
| GitHub Actions | Execução automatizada dos testes |
| GitHub Pages | Publicação dos relatórios |
| GitHub Issues | Registro e acompanhamento de defeitos |
| GitHub Wiki | Documentação dos testes |

---

## 📚 Documentação de testes

A Wiki concentra os principais artefatos produzidos durante o processo de testes da API.

### 📋 [Casos de Testes](Casos-de-Testes)

Documentação dos cenários utilizados para validar os endpoints da API, contendo pré-condições, ações, resultados esperados e pós-condições.

Os casos contemplam cenários de **sucesso e falha**, considerando as regras e possíveis respostas de cada endpoint.

### ⚠️ [Riscos do Produto](Riscos-do-Produto)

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

- 🔐 autenticação;
- 👤 cadastro de usuários;
- 💱 conversão de moedas;
- 📄 especificação OpenAPI.

Essa organização facilita a manutenção dos testes e a identificação dos cenários relacionados a cada funcionalidade.

---
