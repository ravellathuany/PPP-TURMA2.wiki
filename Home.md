# 🎯 EduQuiz — User Stories e Épicos

## 🧩 Épico 1 — Autenticação e Perfis de Usuário

### 🧑‍🎓 Como aluno

**US 1.1 — Registro de Aluno**
Quero poder **me registrar** informando meus dados básicos, para criar minha conta e acessar a plataforma.
**Critérios de aceitação:**

* O registro deve criar o usuário com perfil de aluno.
* Se o email já estiver em uso, deve retornar erro.
* Após o registro, o aluno pode fazer login normalmente.

**US 1.2 — Login de Aluno**
Quero poder **fazer login** com meu email e senha para acessar minhas funcionalidades.
**Critérios de aceitação:**

* A autenticação deve gerar um **JWT Token**.
* O token deve permitir o acesso às rotas exclusivas do aluno.
* Se as credenciais forem inválidas, deve retornar erro.

---

### 👨‍🏫 Como professor (admin)

**US 1.3 — Registro e Login de Professor**
Quero poder **me registrar e logar como professor**, para gerenciar disciplinas e questões.
**Critérios de aceitação:**

* O registro cria o usuário com perfil de professor (admin).
* O login gera um JWT Token com permissões administrativas.
* Professores têm acesso total às rotas protegidas da API.

---

## 🧩 Épico 2 — Gestão de Disciplinas (Subjects)

### 👨‍🏫 Como professor

**US 2.1 — Criar Disciplina**
Quero **criar uma nova disciplina**, para disponibilizá-la aos alunos.
**Critérios de aceitação:**

* Apenas professores podem criar disciplinas.
* O nome da disciplina deve ser único.
* A criação retorna o objeto da disciplina criada.

**US 2.2 — Excluir Disciplina**
Quero **excluir uma disciplina existente**, para manter o sistema organizado.
**Critérios de aceitação:**

* Apenas professores podem excluir disciplinas.
* Se houver questões associadas, o sistema deve removê-las ou impedir a exclusão.

**US 2.3 — Listar Disciplinas**
Quero **listar todas as disciplinas**, para visualizar o conteúdo disponível.
**Critérios de aceitação:**

* Retorna todas as disciplinas cadastradas.
* Disponível para alunos e professores.

---

## 🧩 Épico 3 — Gestão de Questões

### 👨‍🏫 Como professor

**US 3.1 — Adicionar Questão**
Quero **adicionar uma questão** a uma disciplina, para compor o banco de perguntas.
**Critérios de aceitação:**

* Deve estar associada a uma disciplina existente.
* Deve ter enunciado, 5 opções de resposta e apenas 1 correta.
* Pode conter uma imagem (opcional).
* Se a disciplina não existir, a questão não é criada.

**US 3.2 — Remover Questão**
Quero **remover uma questão** existente, para atualizar o conteúdo.
**Critérios de aceitação:**

* Apenas professores podem remover questões.
* Deve retornar confirmação da exclusão.

**US 3.3 — Listar Questões por Disciplina**
Quero **listar todas as questões** de uma disciplina, para visualizar o conteúdo disponível.
**Critérios de aceitação:**

* Retorna enunciado, alternativas e resposta correta.
* Apenas professores podem visualizar as respostas corretas.

---

## 🧩 Épico 4 — Criação e Execução de Quizzes

### 🧑‍🎓 Como aluno

**US 4.1 — Visualizar Disciplinas Disponíveis para Quiz**
Quero **visualizar as disciplinas disponíveis** para gerar um quiz.
**Critérios de aceitação:**

* Apenas disciplinas com pelo menos **3 questões** aparecem como disponíveis.
* Se nenhuma disciplina estiver disponível, o botão “Iniciar Quiz” fica desabilitado.

**US 4.2 — Gerar Quiz Personalizado**
Quero **gerar um quiz personalizado** selecionando de 1 a 4 disciplinas.
**Critérios de aceitação:**

* O aluno deve selecionar entre 1 e 4 disciplinas.
* O sistema retorna 3 questões aleatórias por disciplina escolhida.
* As questões vêm **sem o campo “answer”** no retorno.
* Se alguma disciplina selecionada tiver menos de 3 questões, o quiz não é criado.

**US 4.3 — Responder e Enviar Quiz**
Quero **responder e enviar um quiz**, para verificar meu desempenho.
**Critérios de aceitação:**

* Todas as questões devem ser respondidas antes do envio.
* O envio é feito via rota `/quiz/finish`.
* O sistema avalia respostas e retorna total de acertos, erros e pontuação por matéria.
* Mostra IDs das questões corretas/incorretas, resposta marcada e resposta correta.

**US 4.4 — Visualizar Resultado do Quiz**
Quero **ver o resultado do quiz** visualmente após finalizá-lo.
**Critérios de aceitação:**

* Questões com fundo **verde** se corretas e **vermelho** se incorretas.
* Exibe resumo (acertos, erros e pontuação por disciplina).
* Botão “Voltar à Página Inicial” redireciona para `/student-home`.

---

## 🧩 Épico 5 — Acompanhamento e Estatísticas

### 🧑‍🎓 Como aluno

**US 5.1 — Histórico de Quizzes**
Quero **ver meu histórico de quizzes**, para acompanhar meu progresso.
**Critérios de aceitação:**

* Retorna a lista de quizzes finalizados, IDs e resultados resumidos.
* Mostra a quantidade total de quizzes finalizados.

**US 5.2 — Gráfico Geral de Progresso**
Quero **ver um gráfico com o total de questões respondidas e restantes**, para medir meu progresso geral.
**Critérios de aceitação:**

* Exibir gráfico em formato pizza (ou donut).
* Dados baseados na relação entre total de questões e respondidas.

**US 5.3 — Gráfico de Progresso por Disciplina**
Quero **ver um gráfico por disciplina** mostrando quantas questões já respondi.
**Critérios de aceitação:**

* Campo select permite escolher qualquer disciplina cadastrada.
* O gráfico atualiza automaticamente conforme a disciplina selecionada.
* Por padrão, exibe a primeira disciplina listada.

---

## 🧩 Épico 6 — Gestão de Usuários (Admin)

### 👨‍🏫 Como professor

**US 6.1 — Visualizar Alunos**
Quero **visualizar todos os alunos cadastrados**, para acompanhar o uso da plataforma.
**Critérios de aceitação:**

* Exibe nome, email e ID dos alunos.
* Deve haver opção para retornar à página inicial.

---

## 🧩 Épico 7 — Segurança e Controle de Acesso

### 🔐 Como sistema

**US 7.1 — Controle de Acesso com JWT**
Quero garantir que apenas **usuários autenticados** acessem as rotas protegidas.
**Critérios de aceitação:**

* JWT obrigatório em todas as rotas autenticadas.
* Tokens inválidos ou expirados retornam erro 401.

**US 7.2 — Restrições de Admin**
Quero garantir que apenas **professores** acessem rotas administrativas.
**Critérios de aceitação:**

* Criação e exclusão de disciplinas e questões restritas a admins.

**US 7.3 — Restrições de Aluno**
Quero garantir que apenas **alunos** acessem rotas de quiz.
**Critérios de aceitação:**

* Geração e finalização de quizzes restritas ao perfil de aluno.

