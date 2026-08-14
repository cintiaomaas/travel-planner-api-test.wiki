<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Casos de Teste Tradicionais — API de Cadastro</h1><h2>Referência</h2><p><strong>Endpoint:</strong> <code inline="">POST /api/register</code></p><p><strong>Funcionalidade:</strong> Cadastro de usuário</p><p><strong>Aplicação:</strong> Travel Planner</p><p><strong>Campos obrigatórios:</strong></p>
Campo | Regra
-- | --
name | Obrigatório, mínimo de 2 e máximo de 100 caracteres
email | Obrigatório, formato de e-mail válido e máximo de 254 caracteres
password | Obrigatório, mínimo de 8 e máximo de 128 caracteres

<h2>Observação sobre os testes automatizados</h2><p>O cenário atualmente implementado em <code inline="">register.spec.js</code> cobre apenas o envio de um body vazio para <code inline="">POST /api/register</code>.</p><p>Para deixar a automação alinhada com estes casos tradicionais, ainda podem ser criados testes automatizados correspondentes principalmente aos casos:</p><ul><li><p>CT-API-001 — sucesso;</p></li><li><p>CT-API-003 — nome obrigatório;</p></li><li><p>CT-API-004 — tamanho mínimo do nome;</p></li><li><p>CT-API-005 — e-mail obrigatório;</p></li><li><p>CT-API-006 — formato de e-mail;</p></li><li><p>CT-API-007 — senha obrigatória;</p></li><li><p>CT-API-008 — tamanho mínimo da senha;</p></li><li><p>CT-API-009 — e-mail duplicado.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>