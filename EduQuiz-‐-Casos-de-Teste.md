# Casos de Teste
Baseado na ISO-29119-3.

## Épico 1 — Autenticação e Perfis de Usuário

---

### 🧑‍🎓 Como aluno (via Frontend)

---

| Campo | Valor |
|---|---|
| ID | TC-01 |
| Título | Registro de Aluno com dados válidos (via Frontend) |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | - Aplicação Web disponível<br>- Não existir usuário com o e-mail aluno.teste@exemplo.com |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a tela de registro | Tela de registro é apresentada |
| Passo 2 | Preencher Nome, Email (aluno.teste@exemplo.com) e Senha válidos | Campos aceitos e sem erros de validação |
| Passo 3 | Clicar no botão "Criar Conta" | Mensagem de sucesso e redirecionamento para página de aluno |

Pós-Condições
- Usuário com perfil Aluno criado e disponível para login.

---

| Campo | Valor |
|---|---|
| ID | TC-02 CT-01-006-UI-001 |
| Título | Registro com e-mail inválido (via Frontend) |
| Prioridade | Média |
| Perfil | Aluno |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | - Aplicação Web disponível |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a tela de registro | Tela de registro é apresentada |
| Passo 2 | Preencher campo de Nome e Senha | Os campos são preenchidos |
| Passo 3 | Informar e-mail inválido no campo Email (ex.: "alunosemarroba") | Não surge mensagem de erro |
| Passo 4 | Clicar no botão "Criar Conta" | Mensagem de e-mail inválido é apresentada |

Pós-Condições
- Nenhum usuário criado e surge instrução de corrigir o campo e-mail.

---

| Campo | Valor |
|---|---|
| ID | TC-03 CT-01-006-UI-002 |
| Título | Validação de campos obrigatórios (via Frontend) |
| Prioridade | Média |
| Perfil | Aluno |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | - Aplicação Web disponível |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a tela de registro | Tela de registro é apresentada |
| Passo 2 | Deixar Nome, Email e Senha vazios | N/A |
| Passo 3 | Clicar no botão "Criar Conta" | Os campos exibem mensagens informando que são obrigatórios |

Pós-Condições
- Nenhum usuário é criado e mensagens de aviso informam que os campos são obrigatórios.

---

| Campo | Valor |
|---|---|
| ID | TC-04 CT-02-UI-001 |
| Título | Login de Aluno (via Frontend) |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-02, US 1.2 |
| Pré-Condições | - Usuário Aluno existente |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a tela de Login | Tela de login é apresentada |
| Passo 2 | Preencher campos de Email e Senha (utilizar dados válidos de usuário existente) | Os campos são preenchidos |
| Passo 3 | Clicar no botão "Entrar" | UI armazena token, exibe sucesso e redireciona para /student-home |

Pós-Condições
- Sessão ativa do aluno

---

| Campo | Valor |
|---|---|
| ID | TC-05 CT-02-UI-003 |
| Título | Token de aluno expirado redireciona para login (via Frontend) |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-02, US 7.1 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar tela de Home de Aluno | Tela /student-home é apresentada |
| Passo 2 | Expirar ou Excluir token | N/A |
| Passo 3 | Selecionar uma disciplina | N/A |
| Passo 4 | Clicar em "Iniciar Quiz" | Emitir mensagem de falta de token e redirecionar para página de login |

Pós-Condições
- Usuário permanece desautenticado.

---

| Campo | Valor |
|---|---|
| ID | TC-06 CT-02-UI-004 |
| Título | Sistema sem sessão força retorno ao login (via Frontend) |
| Prioridade | Média |
| Perfil | Aluno |
| Rastreabilidade | CT-02, US 7.1 |
| Pré-Condições | - Sem sessão ativa |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a rota /student-home | Retornar para página de login |

Pós-Condições
- Manter página de login.

---

| Campo | Valor |
|---|---|
| ID | TC-07 CT-03-UI-001 |
| Título | Aluno não acessa telas administrativas (via Frontend) |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-03, US 7.2 |
| Pré-Condições | - Aluno logado |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Navegar para /admin-home | Retorna para /student-home |

Pós-Condições
- Aluno é mantido em rota de aluno.

---

### 🧑‍🎓 Como aluno (via API)

---

| Campo | Valor |
|---|---|
| ID | TC-08 CT-01-003 |
| Título | Bloqueio de e-mail duplicado no registro de Aluno (via API) |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | - Usuário Aluno já cadastrado com e-mail aluno.teste@exemplo.com |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST de registro para o endpoint com e-mail aluno.teste@exemplo.com | Status 409 (Conflict) com mensagem: "error": "Email already registered" |

Pós-Condições
- Nenhuma nova conta criada com e-mail duplicado.

---

| Campo | Valor |
|---|---|
| ID | TC-09 CT-01-005 |
| Título | Unicidade de e-mail entre perfis de aluno e de professor (via API) |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-01, US 1.1, US 1.3 |
| Pré-Condições | - Usuário Aluno cadastrado com e-mail aluno.teste@exemplo.com |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST de registro para o endpoint com e-mail aluno.teste@exemplo.com com "role": "teacher" | Status 409 (Conflict) com mensagem: "error": "Email already registered" |

Pós-Condições
- Um único usuário por e-mail independente do perfil.

---

| Campo | Valor |
|---|---|
| ID | TC-10 CT-01-006-API-001 |
| Título | Validação de formato de e-mail inválido (via API) |
| Prioridade | Média |
| Perfil | Aluno |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST de registro com e-mail "alunosemarroba" e demais campos válidos com permissão de aluno | Status 400/422 com mensagem indicando e-mail inválido |

Pós-Condições
- Nenhum usuário criado com e-mail inválido.

---

| Campo | Valor |
|---|---|
| ID | TC-11 CT-01-006-API-002 |
| Título | Validação de campo Nome ausente (via API) |
| Prioridade | Média |
| Perfil | Aluno |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST de registro sem o campo Nome ("name") | Status 400 (Bad Request) com informação de campo ausente "error": "name, email and password are required" |

Pós-Condições
- Nenhum usuário criado sem Nome.

---
| Campo | Valor |
|---|---|
| ID | TC-12 CT-01-006-API-003 |
| Título | Validação de campo Email ausente (via API) |
| Prioridade | Média |
| Perfil | Aluno |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST de registro sem o campo Email ("email") | Status 400 (Bad Request) com informação de campo ausente "error": "name, email and password are required" |

Pós-Condições
- Nenhum usuário criado sem Email.

---

| Campo | Valor |
|---|---|
| ID | TC-13 CT-01-006-API-004 |
| Título | Validação de campo Senha ausente (via API) |
| Prioridade | Média |
| Perfil | Aluno |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST de registro sem o campo Senha ("password") | Status 400 (Bad Request) com informação de campo ausente "error": "name, email and password are required" |

Pós-Condições
- Nenhum usuário criado sem Senha.

---

| Campo | Valor |
|---|---|
| ID | TC-14 CT-02-API-001 |
| Título | Login de Aluno com credenciais válidas (via API) |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-02, US 1.2 |
| Pré-Condições | - Usuário Aluno existente |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST /login com email e senha do aluno válidas | Retorna Status 200 OK; corpo contém: "user": { "id", "name", "email", "role"} e "token" |

Pós-Condições
- Token válido disponível.

---

| Campo | Valor |
|---|---|
| ID | TC-15 CT-02-API-003 |
| Título | Falha de login com credenciais inválidas (via API) |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-02, US 1.2 |
| Pré-Condições | - Usuário Aluno existente |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST /login com senha incorreta | 401 Unauthorized e nenhum token emitido |

Pós-Condições
- Sem token emitido.

---

| Campo | Valor |
|---|---|
| ID | TC-16 CT-02-API-004 |
| Título | Acesso a rota protegida sem token |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-02, US 7.1 |
| Pré-Condições | - Rota protegida definida |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar requisição para uma rota protegida sem Authorization | 401 Unauthorized |

Pós-Condições
- Nenhum dado protegido exposto.

---

| Campo | Valor |
|---|---|
| ID | TC-17  CT-03-API-001 |
| Título | Aluno tentando criar disciplina (via API) |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-03, US 7.2 |
| Pré-Condições | - Logado como aluno |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST /subjects logado como aluno | 403 Forbidden - Nenhuma disciplina criada |

Pós-Condições
- Nenhuma disciplina criada.

---

| Campo | Valor |
|---|---|
| ID | TC-18 CT-03-API-002 |
| Título | Aluno tentando excluir disciplina (via API) |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-03, US 7.2 |
| Pré-Condições | - Disciplina existente; JWT de aluno |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar DELETE /subjects/{id} logado como aluno | 403 Forbidden - Disciplina não é deletada |

Pós-Condições
- Nenhuma exclusão realizada.

---

### 👨‍🏫 Como professor (admin) (via Frontend)

---

| Campo | Valor |
|---|---|
| ID | TC-19 CT-01-002 |
| Título | Registro de Professor (Admin) com dados válidos (via Frontend) |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-01, US 1.3 |
| Pré-Condições | Não existir usuário com o e-mail prof.teste@exemplo.com |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a tela de registro | Tela de registro é apresentada |
| Passo 2 | Preencher Nome, Email (prof.teste@exemplo.com), Senha e selecionar o checkbox "Sou professor (administrador)" | Campos aceitos e sem erros de validação |
| Passo 3 | Clicar no botão "Criar Conta" | Mensagem de sucesso e redirecionamento para página de professor |

Pós-Condições
- Usuário com perfil Professor criado e disponível para login.

---

| Campo | Valor |
|---|---|
| ID | TC-20 CT-01-006-UI-001 |
| Título | Validação de e-mail inválido (via Frontend) |
| Prioridade | Média |
| Perfil | Admin |
| Rastreabilidade | CT-01, US 1.3 |
| Pré-Condições | - Aplicação Web disponível |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a tela de registro | Tela de registro é apresentada |
| Passo 2 | Preencher campo de Nome e Senha | Os campos são preenchidos |
| Passo 3 | Informar e-mail inválido no campo Email (ex.: "professorsemarroba") | Não surge mensagem de erro |
| Passo 4 | Selecionar o checkbox "Sou professor (administrador)" | Checkbox selecionado |
| Passo 5 | Clicar no botão "Criar Conta" | Mensagem de e-mail inválido é apresentada |

Pós-Condições
- Nenhum usuário criado e surge instrução de corrigir o campo e-mail.

---

| Campo | Valor |
|---|---|
| ID | TC-21 |
| Título | Login de Professor (Admin) (via Frontend) |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-02, US 1.3 |
| Pré-Condições | - Usuário Admin existente |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a tela de Login | Tela de login é apresentada |
| Passo 2 | Preencher campos de Email e Senha (utilizar dados válidos de usuário existente) | Os campos são preenchidos |
| Passo 3 | Clicar no botão "Entrar" | UI armazena token, exibe sucesso e redireciona para /admin-home |

Pós-Condições
- Sessão ativa do admin.

---

| Campo | Valor |
|---|---|
| ID | TC-22 CT-02-UI-003 |
| Título | Token de Professor (admin) expirado redireciona para login (via Frontend) |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-02, US 7.1 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar tela de Home de Professor (Admin) | Tela /admin-home é apresentada |
| Passo 2 | Expirar ou Excluir token | N/A |
| Passo 3 | Clicar em "Nova Questão" | Emitir mensagem de falta de token e redirecionar para página de login |

Pós-Condições
- Usuário permanece desautenticado.

---

| Campo | Valor |
|---|---|
| ID | TC-23 CT-02-UI-004 |
| Título | Sistema sem sessão força retorno ao login (via Frontend) |
| Prioridade | Média |
| Perfil | Admin |
| Rastreabilidade | CT-02, US 7.1 |
| Pré-Condições | - Sem sessão ativa |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a rota /admin-home | Retornar para página de login |

Pós-Condições
- Manter página de login.

---

### 👨‍🏫 Como professor (admin) (via API)

---

| Campo | Valor |
|---|---|
| ID | TC-24 CT-01-003 |
| Título | Bloqueio de e-mail duplicado no registro de Professor (Admin) (via API) |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | - Usuário Professor (Admin) já cadastrado com e-mail professor.teste@exemplo.com |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST de registro para o endpoint com e-mail professor.teste@exemplo.com | Status 409 (Conflict) com mensagem: "error": "Email already registered" |

Pós-Condições
- Nenhuma nova conta criada com e-mail duplicado.

---

| Campo | Valor |
|---|---|
| ID | TC-25 CT-01-006-API-001 |
| Título | Validação de formato de e-mail inválido (via API) |
| Prioridade | Média |
| Perfil | Admin |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST de registro com e-mail "professorsemarroba" e demais campos válidos com permissão de professor | Status 400/422 com mensagem indicando e-mail inválido |

Pós-Condições
- Nenhum usuário criado com e-mail inválido.

---

| Campo | Valor |
|---|---|
| ID | TC-26 CT-01-006-API-002 |
| Título | Validação de campo Nome ausente (via API) |
| Prioridade | Média |
| Perfil | Admin |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST de registro sem o campo Nome ("name") e com permissão de admin | Status 400 (Bad Request) com informação de campo ausente "error": "name, email and password are required" |

Pós-Condições
- Nenhum usuário criado sem Nome.

---

| Campo | Valor |
|---|---|
| ID | TC-27 CT-01-006-API-003 |
| Título | Validação de campo Email ausente (via API) |
| Prioridade | Média |
| Perfil | Admin |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST de registro sem o campo Email ("email") com permissão de admin| Status 400 (Bad Request) com informação de campo ausente "error": "name, email and password are required" |

Pós-Condições
- Nenhum usuário criado sem Email.

---

| Campo | Valor |
|---|---|
| ID | TC-28 CT-01-006-API-004 |
| Título | Validação de campo Senha ausente (via API) |
| Prioridade | Média |
| Perfil | Admin |
| Rastreabilidade | CT-01, US 1.1 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST de registro sem o campo Senha ("password") com permissão admin | Status 400 (Bad Request) com informação de campo ausente "error": "name, email and password are required" |

Pós-Condições
- Nenhum usuário criado sem Senha.

---

| Campo | Valor |
|---|---|
| ID | TC-29 CT-02-API-002 |
| Título | Login de Admin com credenciais válidas (via API) |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-02, US 1.3 |
| Pré-Condições | - Admin existente |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST /login com email e senha do admin válidas | Retorna Status 200 OK; corpo contém: "user": { "id", "name", "email", "role"} e "token" |

Pós-Condições
- Token válido disponível.

---

| Campo | Valor |
|---|---|
| ID | TC-30 CT-02-API-003 |
| Título | Falha de login com credenciais inválidas (via API) |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-02, US 1.3 |
| Pré-Condições | - Admin existente |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar POST /login com senha incorreta | 401 Unauthorized e nenhum token emitido |

Pós-Condições
- Sem token emitido.

---

## Épico 2 — Gestão de Disciplinas (Subjects)

---

### 👨‍🏫 Como professor (via Frontend)

---

| Campo | Valor |
|---|---|
| ID | TC-31 CT-04-UI-ADM-001 |
| Título | Criar disciplina (via Frontend) |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-04, US 2.1 |
| Pré-Condições | - Admin autenticado<br>- Nome de disciplina inédito: "Física 3" |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar tela de Disciplinas (admin) | Lista atual de disciplinas é exibida |
| Passo 2 | Clicar em "Nova Disciplina" | Redirecionar para página de criação de disciplina |
| Passo 3 | Informar "Física 3" e clicar em "Criar Disciplina" | Mensagem de sucesso; "Física 3" aparece na lista sem duplicidade |

Pós-Condições
- Disciplina "Física 3" criada e listada.

---

| Campo | Valor |
|---|---|
| ID | TC-32 CT-04-UI-ADM-002 |
| Título | Impedir criação de disciplina duplicada (via Frontend) |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-04, US 2.1 |
| Pré-Condições | - Já existe "História Geral" criada |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "Nova Disciplina" | Redirecionado para a página de criar disciplina |
| Passo 2 | Informar "História B" e clicar em "Criar Disciplina" | Surge toast informando que disciplina já existe |

Pós-Condições
- Nenhuma disciplina extra criada.

---

| Campo | Valor |
|---|---|
| ID | TC-33 CT-05-UI-ADM-001 |
| Título | Excluir disciplina (via Frontend) |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-05, US 2.2 |
| Pré-Condições | - "matemática" existente |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acionar "Excluir" em "matemática" e confirmar | "matemática" some da listagem; mensagem de sucesso exibida |

Pós-Condições
- Disciplina removida e ausente de todas as listagens/filtro

---

### 👨‍🏫 Como professor (via API)

---

| Campo | Valor |
|---|---|
| ID | TC-34 CT-04-API-ADM-001 |
| Título | Criar disciplina válida (via API) |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-04, US 2.1 |
| Pré-Condições | - Logado como Professor (Admin); nome inédito "Geografia C" |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | POST /subjects {"name":"Geografia C"} | 201 Created - Cria a disciplina |
| Passo 2 | Validar corpo | Subject {id,name:"Geografia C"} |
| Passo 3 | GET /subjects | 200 OK - inclui "Geografia C" |

Pós-Condições
- Disciplina persistida.

---

| Campo | Valor |
|---|---|
| ID | TC-35 CT-04-API-ADM-002 |
| Título | Tentar criar disciplina duplicada (via API) |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-04, US 2.1 |
| Pré-Condições | - Disciplina existente "História B" |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | POST /subjects {"name":"História B"} | 409 Conflict - Informa que disciplina já existe |

Pós-Condições
- Sem disciplina duplicada criada.

---

| Campo | Valor |
|---|---|
| ID | TC-36 CT-04-API-ADM-003 |
| Título | Enviar disciplina sem nome preenchido (via API) |
| Prioridade | Média |
| Perfil | Admin |
| Rastreabilidade | CT-04 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | POST /subjects {} | 400 Bad Request - "error": "name is required" |

Pós-Condições
- Nenhuma disciplina criada.

---

| Campo | Valor |
|---|---|
| ID | TC-37 CT-04-API-ADM-004 |
| Título | Listar disciplinas (via API) |
| Prioridade | Média |
| Perfil | Admin |
| Rastreabilidade | CT-04, US 2.3 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | GET /subjects | 200 OK; retorna a lista de disciplinas com [{id,name}] |

Pós-Condições
- N/A.

---

| Campo | Valor |
|---|---|
| ID | TC-38 CT-04-API-ADM-004 |
| Título | Tentar listar disciplinas sem token (via API) |
| Prioridade | Média |
| Perfil | Admin |
| Rastreabilidade | CT-04, US 2.3 |
| Pré-Condições | - Sem token |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | GET /subjects | 401 Unauthorized |

Pós-Condições
- Nenhuma disciplina é retornada.

---

| Campo | Valor |
|---|---|
| ID | TC-39 CT-05-API-ADM-001 |
| Título | Deletar disciplina existente |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-05, US 2.2 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Deletar uma disciplina existente DELETE /subjects/{Disciplina} | 204 - Disciplina é excluída |
| Passo 2 | GET /subjects | 200 OK - Disciplina não está listada |

Pós-Condições
- Disciplina removida.

---

| Campo | Valor |
|---|---|
| ID | TC-40 CT-05-API-ADM-002 |
| Título | Deletar disciplina inexistente |
| Prioridade | Média |
| Perfil | Admin |
| Rastreabilidade | CT-05 |
| Pré-Condições | - ID inexistente |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Deletar disciplina inexistente DELETE /subjects/{id_inexistente} | 404 Not Found - Informa que disciplina não é encontrada |

Pós-Condições
- N/A.

---

| Campo | Valor |
|---|---|
| ID | TC-41 CT-05-API-ADM-003 |
| Título | Excluir disciplina com questões associadas |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-05 (US 2.2), CT-07 |
| Pré-Condições | - Disciplina com +3 questões associadas |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Deletar disciplina com questões associadas DELETE /subjects/{id_disciplina} | 204 |
| Passo 2 | Buscar pelas questões do ID da disciplina deletada GET /questions?subjectId=id_disciplina | 200 OK - com array vazio (nenhuma questão da disciplina) |

Pós-Condições
- Nenhuma questão ligada a disciplina deletada é retornada.

---

### 🧑‍🎓 Como aluno (via API)

---

| Campo | Valor |
|---|---|
| ID | TC-42 CT-04-API-ALU-001 |
| Título | Listar disciplinas para aluno autenticado |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-04, US 2.3 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | GET /subjects com JWT student | 200 OK; array de Subject |
| Passo 2 | (Sanidade) Sem token | 401 Unauthorized |

Pós-Condições
- N/A

---

| Campo | Valor |
|---|---|
| ID | TC-43 CT-04-API-ADM-004 |
| Título | Listar disciplinas (via API) |
| Prioridade | Média |
| Perfil | Aluno |
| Rastreabilidade | CT-04, US 2.3 |
| Pré-Condições | - Logado como aluno |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | GET /subjects | 200 OK; retorna a lista de disciplinas com [{id,name}] |

Pós-Condições
- N/A.

---

| Campo | Valor |
|---|---|
| ID | TC-44 CT-05-API-ALU-001 |
| Título | Lista do aluno não contém disciplina removida por admin |
| Prioridade | Alta |
| Perfil | Aluno |
| Rastreabilidade | CT-05, US 2.2 |
| Pré-Condições | - Admin removeu disciplina |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Buscar lista de disciplinas GET /subjects | 200 OK; Disciplina excluída por admin está ausente |

Pós-Condições
- N/A

---

## Épico 3 — Gestão de Questões

---

### 👨‍🏫 Como professor (via Frontend)

---

| Campo | Valor |
|---|---|
| ID | TC-45 CT-06-UI-ADM-001 |
| Título | Criar questão válida |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-06, US 3.1 |
| Pré-Condições | - Disciplina existente |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "Nova Questão" | Redirecionar para página de nova questão |
| Passo 2 | Selecionar uma disciplina existente | N/A |
| Passo 3 | Preencher o Enunciado | Campo é preenchido |
| Passo 4 | Adicionar 5 opções de respostas | Lista completa (5) |
| Passo 5 | Selecionar uma opção como Resposta Correta | Apenas 1 selecionada como correta |
| Passo 6 | Anexar a URL de uma imagem | Campo é preenchido com URL |
| Passo 7 | Clicar em "Criar Questão" | Questão aparece na lista da disciplina selecionada sem duplicidade |

Pós-Condições
- Questão criada e listada corretamente.

---

| Campo | Valor |
|---|---|
| ID | TC-46 CT-06-UI-ADM-002 |
| Título | Bloquear criação com menos de 5 opções |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-06, US 3.1 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "Nova Questão" | Redirecionar para página de nova questão |
| Passo 2 | Selecionar uma disciplina existente | N/A |
| Passo 3 | Preencher o Enunciado | Campo é preenchido |
| Passo 4 | Inserir apenas 3 opções de respostas | N/A |
| Passo 5 | Selecionar uma opção como Resposta Correta | Apenas 1 selecionada como correta |
| Passo 6 | Clicar em "Criar Questão" | É exibida mensagem informando que os campos de questões precisam ser preenchidos |

Pós-Condições
- Nenhuma questão salva com <5 opções

---

| Campo | Valor |
|---|---|
| ID | TC-47 CT-06-UI-ADM-005 |
| Título | Criar questão sem imagem (imagem opcional) |
| Prioridade | Baixa |
| Perfil | Admin |
| Rastreabilidade | CT-06 |
| Pré-Condições | - Deixar o campo de URL de imagem vazio |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "Nova Questão" | Redirecionar para página de nova questão |
| Passo 2 | Selecionar uma disciplina existente | N/A |
| Passo 3 | Preencher o Enunciado | Campo é preenchido |
| Passo 4 | Adicionar 5 opções de respostas | Lista completa (5) |
| Passo 5 | Selecionar uma opção como Resposta Correta | Apenas 1 selecionada como correta |
| Passo 6| Clicar em "Criar Questão" | Questão aparece na lista da disciplina selecionada sem duplicidade |

Pós-Condições
- Questão criada e listada corretamente.

---

| Campo | Valor |
|---|---|
| ID | TC-48 CT-07-UI-ADM-001 |
| Título | Listar questões de uma disciplina |
| Prioridade | Alta |
| Perfil | Admin |
| Rastreabilidade | CT-07, US 3.3 |
| Pré-Condições | |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar uma disciplina e clicar em "Questões" | Lista exibida de questões relacionadas a disciplina é exibida |
| Passo 2 | Conferir campos | answerIndex visível ao admin; opções e texto corretos |
| Passo 3 | Verificar consistência | Número de questões condiz com API |

Pós-Condições
- Visão completa do admin confirmada










































