## Baseado na ISO-29119-3.

| ID | Condição de Teste | Prioridade | US |
|---|---|---|---|
| CT-01 | Cadastro de usuários (aluno/admin) sem duplicidade de e-mail | Alta | US 1.1, US 1.3 |
| CT-02 | Verificar controle de acesso: apenas usuários autenticados devem acessar rotas protegidas. Autenticação via JWT (sucesso e falhas 401) | Alta | US 1.2, US 1.3, US 7.1 |
| CT-03 | Verificar controle de acesso. Autorização por perfil (403), diferenciando rotas permitidas para admins e alunos | Alta | US 7.2, US 7.3, US 1.2, US 1.3 |
| CT-04 | Disciplinas: criar (nome único) e listar para alunos/admins | Alta | US 2.1, US 2.3 |
| CT-05 | Excluir (admin) disciplina com cascata; sumir de listagens e recalcular estatísticas | Alta | US 2.2, US 4.1, US 5.2, US 5.3 |
| CT-06 | Questões: adicionar (admin) (enunciado, 5 opções, 1 correta, imagem opcional) | Alta | US 3.1 |
| CT-07 | Questões: remover (admin) e consultar/listar por disciplina/ID conforme perfil de usuário | Alta | US 3.2, US 3.3 |
| CT-08 | Elegibilidade para quiz (≥3 questões por disciplina; 1–4 disciplinas) | Alta | US 4.1, US 4.2 |
| CT-09 | Criação do quiz: 3 questões aleatórias por disciplina e ocultação de “answer” | Alta | US 4.2 |
| CT-10 | Execução do quiz: selecionar apenas uma resposta correta; impedir envio do quiz até todas as questões estarem respondidas | Alta | US 4.3 |
| CT-11 | Finalização e correção do quiz; validação e resultado | Alta | US 4.3 |
| CT-12 | Validar botão “Voltar à Página Inicial” após finalização do quiz| Baixa | US 4.4 |
| CT-13 | Exibição de resultado: cores (acerto/erro), manter questões e voltar à home | Média | US 4.4 |
| CT-14 | Histórico de quizzes (lista e contagem) | Alta | US 5.1 |
| CT-15 | Gráfico geral (respondidas vs total) com atualização imediata | Média | US 5.2 |
| CT-16 | Gráfico por disciplina: seleção livre, padrão na primeira vez que aparece e atualização ao trocar | Média | US 5.3 |
| CT-17 | Listagem de alunos (nome, e-mail, ID) restrita a admins | Média | US 6.1 |
| CT-18 | Integração frontend–API: tratamento consistente de erros 401/403 | Média | US 7.1, 7.3 |