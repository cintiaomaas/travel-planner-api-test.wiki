# Casos de Teste Tradicionais - API de Cadastro

## 1. Informacoes Gerais

-   **Funcionalidade:** Cadastro de usuario
-   **Endpoint:** `POST /api/register`
-   **Aplicacao:** Travel Planner
-   **Tipo de teste:** Teste de API
-   **Referencia:** ISO/IEC/IEEE 29119-3
-   **Contrato da API:** `swagger.json`

## 2. Regras dos Campos

  -----------------------------------------------------------------------
  Campo                   Obrigatorio             Regra
  ----------------------- ----------------------- -----------------------
  `name`                  Sim                     Deve possuir entre 2 e
                                                  100 caracteres

  `email`                 Sim                     Deve possuir formato de
                                                  e-mail valido e no
                                                  maximo 254 caracteres

  `password`              Sim                     Deve possuir entre 8 e
                                                  128 caracteres
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## CT-API-001 - Cadastro de usuario realizado com sucesso

**ID:** CT-API-001

**Titulo:** Cadastro de usuario realizado com sucesso

### Pre-condicoes

-   API do Travel Planner deve estar disponivel.
-   Endpoint `POST /api/register` deve estar acessivel.
-   Possuir um endereco de e-mail ainda nao cadastrado.
-   Possuir nome, e-mail e senha que atendam as regras de validacao.

### Dados de teste

``` json
{
  "name": "Maria Silva",
  "email": "maria.teste@example.com",
  "password": "Senha123!"
}
```

### Acoes e resultados esperados

1.  **Acao:** Preparar uma requisicao `POST` para `/api/register`.
    -   **Resultado esperado:** O endpoint deve estar disponivel para
        receber a solicitacao.
2.  **Acao:** Informar o campo `name` com um valor valido.
    -   **Resultado esperado:** O nome deve ser aceito por possuir entre
        2 e 100 caracteres.
3.  **Acao:** Informar o campo `email` com um endereco valido e ainda
    nao cadastrado.
    -   **Resultado esperado:** O e-mail deve ser aceito pela validacao.
4.  **Acao:** Informar o campo `password` com uma senha entre 8 e 128
    caracteres.
    -   **Resultado esperado:** A senha deve ser aceita pela validacao.
5.  **Acao:** Enviar a requisicao.
    -   **Resultado esperado:** A API deve retornar HTTP `201 Created`.
6.  **Acao:** Validar o corpo da resposta.
    -   **Resultado esperado:** A resposta deve possuir o objeto `data`.
7.  **Acao:** Validar os dados do usuario retornado.
    -   **Resultado esperado:** O objeto deve possuir `id`, `name` e
        `email`.

### Pos-condicoes

-   O usuario deve permanecer cadastrado no sistema.
-   O e-mail utilizado deve ficar associado ao usuario criado.

------------------------------------------------------------------------

## CT-API-002 - Cadastro sem informar os campos obrigatorios

**ID:** CT-API-002

**Titulo:** Cadastro rejeitado quando nenhum campo obrigatorio e
informado

### Pre-condicoes

-   API do Travel Planner deve estar disponivel.
-   Endpoint `POST /api/register` deve estar acessivel.

### Dados de teste

``` json
{}
```

### Acoes e resultados esperados

1.  **Acao:** Preparar uma requisicao `POST` para `/api/register`.
    -   **Resultado esperado:** O endpoint deve estar disponivel.
2.  **Acao:** Informar um objeto vazio `{}` no body.
    -   **Resultado esperado:** A requisicao deve ser recebida para
        validacao.
3.  **Acao:** Enviar a requisicao.
    -   **Resultado esperado:** A API deve identificar que `name`,
        `email` e `password` nao foram informados.
4.  **Acao:** Validar o status HTTP.
    -   **Resultado esperado:** A API deve retornar erro de validacao.
5.  **Acao:** Validar o corpo da resposta.
    -   **Resultado esperado:** A resposta deve indicar que existem
        dados de cadastro invalidos.

### Pos-condicoes

-   Nenhum usuario deve ser cadastrado.
-   Nenhum novo registro deve ser persistido.

> **Observacao:** Este cenario possui correspondencia com o teste
> automatizado existente em `tests/register/register.spec.js`.

------------------------------------------------------------------------

## CT-API-003 - Cadastro sem nome

**ID:** CT-API-003

**Titulo:** Cadastro rejeitado quando o nome nao e informado

### Pre-condicoes

-   API deve estar disponivel.
-   Possuir um endereco de e-mail ainda nao cadastrado.

### Dados de teste

``` json
{
  "email": "semnome@example.com",
  "password": "Senha123!"
}
```

### Acoes e resultados esperados

1.  **Acao:** Preparar uma requisicao `POST` para `/api/register`.
    -   **Resultado esperado:** O endpoint deve estar disponivel.
2.  **Acao:** Informar `email` e `password` validos.
    -   **Resultado esperado:** Os campos devem ser recebidos para
        validacao.
3.  **Acao:** Nao informar o campo `name`.
    -   **Resultado esperado:** A ausencia do campo deve ser
        identificada.
4.  **Acao:** Enviar a requisicao.
    -   **Resultado esperado:** A API deve retornar HTTP
        `400 Bad Request`.
5.  **Acao:** Validar o corpo da resposta.
    -   **Resultado esperado:** A resposta deve indicar erro de
        validacao relacionado ao campo `name`.

### Pos-condicoes

-   Nenhum usuario deve ser cadastrado.

------------------------------------------------------------------------

## CT-API-004 - Cadastro com nome menor que o permitido

**ID:** CT-API-004

**Titulo:** Cadastro rejeitado quando o nome possui menos de 2
caracteres

### Pre-condicoes

-   API deve estar disponivel.
-   Possuir um endereco de e-mail ainda nao cadastrado.

### Dados de teste

``` json
{
  "name": "A",
  "email": "nomecurto@example.com",
  "password": "Senha123!"
}
```

### Acoes e resultados esperados

1.  **Acao:** Informar `name` contendo apenas 1 caractere.
    -   **Resultado esperado:** O valor deve ser recebido para
        validacao.
2.  **Acao:** Informar um `email` valido.
    -   **Resultado esperado:** O e-mail deve ser considerado valido.
3.  **Acao:** Informar uma `password` valida.
    -   **Resultado esperado:** A senha deve ser considerada valida.
4.  **Acao:** Enviar a requisicao.
    -   **Resultado esperado:** A API deve retornar HTTP
        `400 Bad Request`.
5.  **Acao:** Validar o corpo da resposta.
    -   **Resultado esperado:** A resposta deve indicar erro relacionado
        ao campo `name`.

### Pos-condicoes

-   Nenhum usuario deve ser cadastrado.

------------------------------------------------------------------------

## CT-API-005 - Cadastro sem e-mail

**ID:** CT-API-005

**Titulo:** Cadastro rejeitado quando o e-mail nao e informado

### Pre-condicoes

-   API deve estar disponivel.

### Dados de teste

``` json
{
  "name": "Maria Silva",
  "password": "Senha123!"
}
```

### Acoes e resultados esperados

1.  **Acao:** Informar um `name` valido.
    -   **Resultado esperado:** O nome deve ser aceito.
2.  **Acao:** Informar uma `password` valida.
    -   **Resultado esperado:** A senha deve ser aceita.
3.  **Acao:** Nao informar o campo `email`.
    -   **Resultado esperado:** A ausencia do campo deve ser
        identificada.
4.  **Acao:** Enviar a requisicao.
    -   **Resultado esperado:** A API deve retornar HTTP
        `400 Bad Request`.
5.  **Acao:** Validar o corpo da resposta.
    -   **Resultado esperado:** A resposta deve indicar erro relacionado
        ao campo `email`.

### Pos-condicoes

-   Nenhum usuario deve ser cadastrado.

------------------------------------------------------------------------

## CT-API-006 - Cadastro com e-mail invalido

**ID:** CT-API-006

**Titulo:** Cadastro rejeitado quando o formato do e-mail e invalido

### Pre-condicoes

-   API deve estar disponivel.

### Dados de teste

``` json
{
  "name": "Maria Silva",
  "email": "email-invalido",
  "password": "Senha123!"
}
```

### Acoes e resultados esperados

1.  **Acao:** Informar um `name` valido.
    -   **Resultado esperado:** O nome deve ser aceito.
2.  **Acao:** Informar `email` com formato invalido.
    -   **Resultado esperado:** O valor deve ser recebido para
        validacao.
3.  **Acao:** Informar uma `password` valida.
    -   **Resultado esperado:** A senha deve ser aceita.
4.  **Acao:** Enviar a requisicao.
    -   **Resultado esperado:** A API deve retornar HTTP
        `400 Bad Request`.
5.  **Acao:** Validar o corpo da resposta.
    -   **Resultado esperado:** A resposta deve indicar erro relacionado
        ao campo `email`.

### Pos-condicoes

-   Nenhum usuario deve ser cadastrado.

------------------------------------------------------------------------

## CT-API-007 - Cadastro sem senha

**ID:** CT-API-007

**Titulo:** Cadastro rejeitado quando a senha nao e informada

### Pre-condicoes

-   API deve estar disponivel.
-   Possuir um endereco de e-mail ainda nao cadastrado.

### Dados de teste

``` json
{
  "name": "Maria Silva",
  "email": "semsenha@example.com"
}
```

### Acoes e resultados esperados

1.  **Acao:** Informar um `name` valido.
    -   **Resultado esperado:** O nome deve ser aceito.
2.  **Acao:** Informar um `email` valido.
    -   **Resultado esperado:** O e-mail deve ser aceito.
3.  **Acao:** Nao informar o campo `password`.
    -   **Resultado esperado:** A ausencia do campo deve ser
        identificada.
4.  **Acao:** Enviar a requisicao.
    -   **Resultado esperado:** A API deve retornar HTTP
        `400 Bad Request`.
5.  **Acao:** Validar o corpo da resposta.
    -   **Resultado esperado:** A resposta deve indicar erro relacionado
        ao campo `password`.

### Pos-condicoes

-   Nenhum usuario deve ser cadastrado.

------------------------------------------------------------------------

## CT-API-008 - Cadastro com senha menor que o permitido

**ID:** CT-API-008

**Titulo:** Cadastro rejeitado quando a senha possui menos de 8
caracteres

### Pre-condicoes

-   API deve estar disponivel.
-   Possuir um endereco de e-mail ainda nao cadastrado.

### Dados de teste

``` json
{
  "name": "Maria Silva",
  "email": "senhacurta@example.com",
  "password": "1234567"
}
```

### Acoes e resultados esperados

1.  **Acao:** Informar um `name` valido.
    -   **Resultado esperado:** O nome deve ser aceito.
2.  **Acao:** Informar um `email` valido.
    -   **Resultado esperado:** O e-mail deve ser aceito.
3.  **Acao:** Informar `password` contendo apenas 7 caracteres.
    -   **Resultado esperado:** O valor deve ser recebido para
        validacao.
4.  **Acao:** Enviar a requisicao.
    -   **Resultado esperado:** A API deve retornar HTTP
        `400 Bad Request`.
5.  **Acao:** Validar o corpo da resposta.
    -   **Resultado esperado:** A resposta deve indicar erro relacionado
        ao campo `password`.

### Pos-condicoes

-   Nenhum usuario deve ser cadastrado.

------------------------------------------------------------------------

## CT-API-009 - Cadastro com e-mail ja existente

**ID:** CT-API-009

**Titulo:** Cadastro rejeitado quando o e-mail ja esta cadastrado

### Pre-condicoes

-   API deve estar disponivel.
-   Deve existir previamente um usuario cadastrado com o e-mail
    utilizado no teste.

### Dados de teste

``` json
{
  "name": "Maria Silva",
  "email": "usuario.existente@example.com",
  "password": "Senha123!"
}
```

### Acoes e resultados esperados

1.  **Acao:** Garantir que o e-mail utilizado ja esteja cadastrado.
    -   **Resultado esperado:** Deve existir um usuario associado ao
        e-mail.
2.  **Acao:** Preparar uma nova solicitacao utilizando o mesmo e-mail.
    -   **Resultado esperado:** Os dados devem ser recebidos para
        processamento.
3.  **Acao:** Enviar a requisicao `POST /api/register`.
    -   **Resultado esperado:** A API deve identificar que o e-mail ja
        esta cadastrado.
4.  **Acao:** Validar o status HTTP.
    -   **Resultado esperado:** A API deve retornar HTTP `409 Conflict`.
5.  **Acao:** Validar o corpo da resposta.
    -   **Resultado esperado:** A resposta deve indicar que o e-mail ja
        esta cadastrado.

### Pos-condicoes

-   Nenhum novo usuario deve ser criado.
-   O cadastro original deve permanecer inalterado.

------------------------------------------------------------------------

## CT-API-010 - Erro interno durante o cadastro

**ID:** CT-API-010

**Titulo:** Cadastro nao realizado quando o servico apresenta erro
interno

### Pre-condicoes

-   API deve estar disponivel para receber requisicoes.
-   Deve existir uma condicao controlada capaz de provocar falha interna
    durante o processamento do cadastro.

### Dados de teste

``` json
{
  "name": "Maria Silva",
  "email": "falha@example.com",
  "password": "Senha123!"
}
```

### Acoes e resultados esperados

1.  **Acao:** Preparar dados validos para cadastro.
    -   **Resultado esperado:** Os dados devem atender as regras de
        validacao.
2.  **Acao:** Simular ou provocar uma indisponibilidade interna
    utilizada pelo processo de cadastro.
    -   **Resultado esperado:** A API deve receber a solicitacao, mas
        nao conseguir concluir o cadastro.
3.  **Acao:** Enviar a requisicao `POST /api/register`.
    -   **Resultado esperado:** A solicitacao deve ser processada ate
        ocorrer a falha interna.
4.  **Acao:** Validar o status HTTP.
    -   **Resultado esperado:** A API deve retornar HTTP
        `500 Internal Server Error`.
5.  **Acao:** Validar o corpo da resposta.
    -   **Resultado esperado:** A resposta deve indicar que ocorreu um
        erro durante o processamento do cadastro.

### Pos-condicoes

-   Nenhum usuario deve ser cadastrado.
-   Nenhum registro parcial deve permanecer persistido.

------------------------------------------------------------------------

## 3. Matriz de Cobertura

| ID             | Cenário                         | Resultado Esperado          |
| -------------- | ------------------------------- | --------------------------- |
| **CT-API-001** | Cadastro com dados válidos      | `201 Created`               |
| **CT-API-002** | Cadastro com body vazio         | Erro de validação           |
| **CT-API-003** | Nome não informado              | `400 Bad Request`           |
| **CT-API-004** | Nome com menos de 2 caracteres  | `400 Bad Request`           |
| **CT-API-005** | E-mail não informado            | `400 Bad Request`           |
| **CT-API-006** | E-mail em formato inválido      | `400 Bad Request`           |
| **CT-API-007** | Senha não informada             | `400 Bad Request`           |
| **CT-API-008** | Senha com menos de 8 caracteres | `400 Bad Request`           |
| **CT-API-009** | E-mail já cadastrado            | `409 Conflict`              |
| **CT-API-010** | Erro interno no cadastro        | `500 Internal Server Error` |

## 4. Cobertura Automatizada

Atualmente, o cenario de envio do cadastro sem os campos obrigatorios
possui cobertura no arquivo:

`tests/register/register.spec.js`

Os demais casos podem ser utilizados como base para ampliacao da
cobertura automatizada da API.

## Cenários recomendados para automação

* **CT-API-001:** cadastro realizado com sucesso.
* **CT-API-003:** validação de nome obrigatório.
* **CT-API-004:** validação do tamanho mínimo do nome.
* **CT-API-005:** validação de e-mail obrigatório.
* **CT-API-006:** validação do formato do e-mail.
* **CT-API-007:** validação de senha obrigatória.
* **CT-API-008:** validação do tamanho mínimo da senha.
* **CT-API-009:** tentativa de cadastro utilizando e-mail já existente.

---

# 5. Observações

* Os casos foram elaborados com base no contrato definido no `swagger.json`.
* Os casos seguem uma estrutura inspirada na **ISO/IEC/IEEE 29119-3**.
* Cada ação possui seu respectivo resultado esperado.
* O código HTTP `201` representa cadastro realizado com sucesso.
* O código HTTP `400` representa dados de cadastro inválidos.
* O código HTTP `409` representa conflito causado por e-mail já cadastrado.
* O código HTTP `500` representa erro interno durante o processamento do cadastro.
* O contrato da API deve ser considerado a referência para definição dos resultados esperados.
