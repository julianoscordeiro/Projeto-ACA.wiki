**Histórico da Revisão**

Data | Versão | Descrição | Autor
---- | ------ | --------- | -----
18/10/2019 | 1.0 |  Manter Questão; Manter Provas | Juliano Cordeiro

**1.Caso de uso: UC01 – Manter Questões.**

1.[IN] Usuário informa sua identificação (e-mail, senha);

2.[OUT] O sistema informa as opções disponíveis (questões, provas, turmas, correções, relatórios);
3.[IN] O usuário seleciona questões;

4.[OUT] O sistema retorna a lista de questões do usuário (assunto, unidade curricular, enunciado) e informa as opções disponíveis (deletar, buscar questão, criar questão);

Criar questão:

1.[IN] O Usuário seleciona a opção criar questão;

2.[OU] O Sistema apresenta o formulário para inclusão dos dados (unidade curricular, assunto, enunciado, alternativas, resposta) e as opções de ação (salvar, cancelar);

3.[IN] O Usuário informa os dados e seleciona salvar questão;

4.[OUT] O sistema cadastra a questão criada;

Consultar questão:

1.[IN] O Usuário seleciona a opção buscar;

2.[IN] O Usuário informa a disciplina ou assunto e seleciona buscar;

3.[OUT] O sistema retorna a lista de provas;

Deletar questão:

1.[IN] O Usuário seleciona a opção deletar;

2.[OU] O sistema solicita a confirmação da ação;

3.[IN] O Usuário confirma a ação;

4.[OUT] O sistema deleta a questão da lista de questões do usuário;

**2.Caso de uso: UC02 – Manter Provas.**

1.[IN] Usuário informa sua identificação (e-mail, senha);

2.[OUT] O sistema informa as opções disponíveis (questões, provas, turmas, correções, relatórios);

3.[IN] O usuário seleciona provas;

4.[OUT] O sistema retorna a lista de provas do usuário (nome, assunto, unidade curricular, número de questões) e informa as opções disponíveis (editar, excluir, buscar, visualizar, criar prova);

Criar prova:

1.[IN] O Usuário seleciona a opção criar prova;

2.[OU] O Sistema apresenta o formulário para inclusão dos dados (nome, assunto, unidade curricular, questões) e as opções de ação (criar prova, cancelar, visualizar questão, adicionar questão);

3.[IN] O Usuário informa os dados, adiciona as questões e seleciona criar prova;

4.[OUT] O sistema cadastra a prova criada;

Editar prova:

1.[IN] O Usuário seleciona a opção editar;

2.[OU] O Sistema apresenta o formulário dos dados da prova (nome, assunto, unidade curricular, questões) e as opções de ação (criar prova, cancelar, visualizar questão, adicionar questão);

3.[IN] O Usuário edita os dados e seleciona salvar;

4.[OUT] O sistema atualiza os dados da prova cadastrada;

Consultar prova:

1.[IN] O Usuário seleciona a opção consultar;

2.[IN] O Usuário informa a disciplina e seleciona buscar;

3.[OUT] O sistema retorna a lista de provas da disciplina;

Deletar prova:

1.[IN] O Usuário seleciona a opção deletar;

2.[OU] O sistema solicita a confirmação da ação;

3.[IN] O Usuário confirma a ação;

4.[OUT] O sistema deleta a prova da lista de provas do usuário;



