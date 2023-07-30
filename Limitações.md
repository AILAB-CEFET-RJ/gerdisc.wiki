* Melhorar a relação entre as propriedades de navegação do entity framework,

* Criar telas faltantes no frontend, já existem os endpoint porém ainda falta as telas. 
Algumas delas são: pagina de adicionar materias e CRUD de linhas de pesquisa.

* Adicionar validações mais especificas nos campos. Backend e Frontend.

* Adicionar validação na criação das entidades, como não poder criar 2 alunos com o mesmo CPF. Nos services(backend)

* Melhorar templates para o envio de email.

* Adicionar filtros e paginação nos endpoints e nas tabelas do front.

* Tratamento de erro no front, (mostrar os erros que o back retorna).

* Criação de relatorios.

* Melhorar mensagens de erros do back, talvez traduzi-las para ficar mais claro.

* Melhorar o mapeamento doque aparece nas tabelas.

* fazer logout de login.

* Criação de testes unitários e de integração.

* Alterações sugeridas pela professora kele:
PAINEL ALUNOS
Retirar a hora:min:segundos dos campos Data de Defesa e Data de Qualificação, pois só precisamos da data. Estes campos precisam ficar invertidos. Primeiro é Qualificação e depois Defesa.
No Perfil do Estudante devem aparecer todos os dados dele.
Editar Estudante: não consegui editar os campos CPF, Matricula, Data de Matricula, Data de Entrada, Data de Nascimento. Não acontece nada ao clicar no botão Update. Quando permite clicar no botão, a atualização não é feita de fato.
Trocar o nome ‘Criar Extensão’ para ‘Prorrogação’
Ao Criar Dissertação, não aparece nenhuma mensagem, nem de sucesso e nem de erro. Não consigo ver em nenhum lugar se a dissertação e orientador e coorientador foram adicionados para o aluno (informações faltantes no Perfil do Estudante).
Cadastro de novos alunos: 
A ordem dos campos é: Matrícula, Edital, Nome, CPF, Sexo, E-mail, Data de Nascimento, Instituição de Formação, Tipo da Instituição, Curso, Área, Ano de Formado, Bolsa
Faltaram os campos:  sexo, status do aluno e proficiência em inglês.
Bolsa – o default é: Sem bolsa. Os demais nomes são grafados em maiúsculo: CEFET/RJ, CAPES, FAPERJ
Não temos Data de Matrícula, e sim o número do edital e a Data de Entrada
Corrigir a palavra Instituição de Graduação
Área: as opções estão em inglês. As opções são: COMPUTAÇÃO, ENGENHARIA, EXATAS, HUMANAS, BIOLÓGICA
Tipo de Instituição: PÚBLICA, PARTICULAR, CEFET/RJ
Ao tentar cadastrar um Novo Estudante, quando clica em Submeter, aparece o erro Error while processing request. Pelo visto o erro é no CPF. Vocês colocaram validação no campo CPF? Quando inseri com CPF correto, o estudante foi adicionado, e quando inseria um número qualquer para um CPF, não. É necessário dar mensagens de erro. Mas a atualização, de fato, não acontece.
PAINEL PROFESSORES
Para padronização, a seta na coluna Opções deveria ir para o Perfil do Professor e não atualização
Ter o botão de Editar Professor
Ao clicar na seta e abrir a opção de Edição, os campos CPF e Matricula não permitiram atualização. Ao clicar no botão Update, parece que atualiza (volta para a página do perfil), mas não atualizou.
Ao tentar cadastrar um Novo Professor, quando clica em Submeter, aparece o erro Error while processing request, mas insere. Pelo visto o erro é no CPF. Vocês colocaram validação no campo CPF? Mesma situação do item 8 da lista de alunos. 

PAINEL PESQUISADORES
Não há opção para Editar Pesquisadores
Ao criar novo Pesquisador, mesmas ocorrências como citado para Estudantes e Professores.
PAINEL 	DISSERTAÇÕES
Não há opção para Editar dissertações
Não apresenta o nome do coorientador, caso exista
PAINEL 	PROJETOS
Por padronização, ao clicar na seta do menu Opções deveria ser o Perfil do Projeto. No lugar, abre-se um campo de atualização. Nesse campo (Editar Projeto – que está faltando), o botão é Update (Atualizar) e não Submit.
PAINEL 	EXTENSÕES
Não há botão para Editar Extensões
PAINEL 	CSV
O que se espera nesse csv? Quais campos/painel ele vai carregar?
USUÁRIOS DO SISTEMA
Faltou botão adicionar/atualizar/excluir usuários do sistema



