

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
