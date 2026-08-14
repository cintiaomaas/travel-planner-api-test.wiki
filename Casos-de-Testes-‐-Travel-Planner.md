<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Casos de Teste Tradicionais — API de Cadastro</h1><h2>1. Informações Gerais</h2>
Item | Descrição
-- | --
Funcionalidade | Cadastro de usuário
Endpoint | POST /api/register
Aplicação | Travel Planner
Tipo de teste | Teste de API
Referência | ISO/IEC/IEEE 29119-3
Contrato da API | swagger.json

<hr><h1>4. Cobertura Automatizada</h1><p>Atualmente, o cenário de envio do cadastro sem os campos obrigatórios possui cobertura no arquivo:</p><p><code inline="">tests/register/register.spec.js</code></p><p>Os demais casos podem ser utilizados como base para ampliação da cobertura automatizada da API.</p><h2>Cenários recomendados para automação</h2><ul><li><p><strong>CT-API-001:</strong> cadastro realizado com sucesso.</p></li><li><p><strong>CT-API-003:</strong> validação de nome obrigatório.</p></li><li><p><strong>CT-API-004:</strong> validação do tamanho mínimo do nome.</p></li><li><p><strong>CT-API-005:</strong> validação de e-mail obrigatório.</p></li><li><p><strong>CT-API-006:</strong> validação do formato do e-mail.</p></li><li><p><strong>CT-API-007:</strong> validação de senha obrigatória.</p></li><li><p><strong>CT-API-008:</strong> validação do tamanho mínimo da senha.</p></li><li><p><strong>CT-API-009:</strong> tentativa de cadastro utilizando e-mail já existente.</p></li></ul><hr><h1>5. Observações</h1><ul><li><p>Os casos foram elaborados com base no contrato definido no <code inline="">swagger.json</code>.</p></li><li><p>Os casos seguem uma estrutura inspirada na <strong>ISO/IEC/IEEE 29119-3</strong>.</p></li><li><p>Cada ação possui seu respectivo resultado esperado.</p></li><li><p>O código HTTP <code inline="">201</code> representa cadastro realizado com sucesso.</p></li><li><p>O código HTTP <code inline="">400</code> representa dados de cadastro inválidos.</p></li><li><p>O código HTTP <code inline="">409</code> representa conflito causado por e-mail já cadastrado.</p></li><li><p>O código HTTP <code inline="">500</code> representa erro interno durante o processamento do cadastro.</p></li><li><p>O contrato da API deve ser considerado a referência para definição dos resultados esperados.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>