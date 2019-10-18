**Histórico da Revisão**

Data | Versão | Descrição | Autor
---- | ------ | --------- | -----
18/10/2019 | 1.0 | Introdução; Itens 1, 2 | Juliano Cordeiro

**1. Introdução**

Esse documento descreve as regras de negócio do Prova Pro.

1.1 Finalidade

Descrever as regras de negócio estabelecidas cliente a serem acopladas no sistema.

1.2 Escopo

Para este plano foram considerados os aspectos da Visão do sistema.

1.3 Visão Geral
Este artefato está dividido nas seguintes seções: Introdução, Definições e Descrição das Regras de Negócio.

**2. Definições**

Nesta seção serão listadas as regras de negócios que devem ser atribuídas ao sistema para o seu correto funcionamento. Cada Regra de negócio está identificada por um código denominado RN e o número da mesma.

Usuários

ID | Descrição
-- | ---------
RN01 | O usuário durante a realização do cadastro no sistema, deverá informar seu e-mal e senha.
RN02 | A senha do usuário deve ser no mínimo de 8 caracteres, podendo conter caracteres especiais.
RN03 | No formulário do cadastro, deverá conter dois campos para a validação da senha, sendo obrigatório o preenchimento.

RN04 - Campos a serem preenchidos no cadastro:
	
Campo | Formato	| Obrigatoriedade
----- | ------- | ---------------
Nome | Texto | Sim
Email | x at x dot com | Sim
Senha | RN 02 | Sim

Questão

RN05 - Campos a serem preenchidos no cadastro de questão:

Campo | Formato	| Obrigatoriedade
----- | ------- | ---------------
Assunto	| Texto	| Sim
Enunciado | Texto | Não
Alternativas | Texto | Não
Resposta | ... | Não
Imagem | ... | Não

ID | Descrição
-- | ---------
RN06 | Uma grade padrão é gerada a partir da questão criada na página de questões e criar prova.
RN07 | As questões ficam disponível adicionar em provas.

Prova

RN08 - Campos a serem preenchidos no cadastro de prova:

Campo | Formato	| Obrigatoriedade
----- | ------- | ---------------
Nome	| Texto	| Sim
Unidade | Texto | Não
Assunto | Texto | Não
Questões | ... | Não

ID | Descrição
-- | ---------
RN09 | Uma grade padrão é gerada a partir da prova criada na página de prova e adicionar prova a turma.

Turma e Alunos

RN010 - Campos a serem preenchidos no cadastro de turma:

Campo | Formato	| Obrigatoriedade
----- | ------- | ---------------
Nome	| Texto	| Sim
Insituição | Texto | Não
Curso | Texto | Não
Periodo | Texto | Não
Semestre | Texto | Não
Alunos | ... | Não

RN10 - Campos a serem preenchidos no cadastro de aluno:

Campo | Formato	| Obrigatoriedade
----- | ------- | ---------------
Nome	| Texto	| Sim
Email | x at x dot com | Não

ID | Descrição
-- | ---------
RN11 | Uma grade padrão é gerada a partir da turma criada na página de turmas.
RN12 | Uma grade padrão é gerada a partir do aluno criada na página de aluno.
RN13 | Fica disponível a função adicionar prova quanto a turma é criada.
RN14 | Uma grade padrão é gerada a partir da prova adicionada a uma turma.
RN15 | O usuário pode exportar a prova em arquivo pdf para impressão após adicionar prova a turma.
RN16 | O usuário pode importar arquivo XLSX e CSV com os dados de aluno.


