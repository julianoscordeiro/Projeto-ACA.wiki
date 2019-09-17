**Histórico da Revisão**

Data | Versão | Descrição | Autor
---- | ------ | --------- | -----
16/09/2019 | 1.0 | Criação do documento | Juliano Cordeiro
17/09/2019 | 1.1 | Formatação do Documento; Itens 1, 2, 3 e 4| Juliano Cordeiro

1. Introdução

O presente documento trata do plano de desenvolvimento de software utilizado para desenvolver o sistema de correção e elaboração de exames Prova Pro.

1.1 Finalidade
Sua finalidade é definir o planos e aspectos para o desenvolvimento de software organizando o processo a fim de que todos os envolvidos tenham conhecimento de como se trabalhar.

1.2 Escopo
Este plano está dividido em:

* Processo de desenvolvimento de software adotado: Processo Unificado (UP);
* Definições gerais;
* Visão do Sistema.

1.3 Referências

[Resumo Expandido](https://github.com/julianoscordeiro/Projeto-ACA/files/3622534/PI_ACA_SEPEI2019.1.pdf)

[Documento de Visão](https://github.com/julianoscordeiro/Projeto-ACA/wiki/Documento-de-Vis%C3%A3o)

1.4 Visão Geral

O documento trata da visão geral do projeto, da organização do projeto e do processo de gerenciamento, de três itens essenciais para desenvolver uma aplicação.

2. Visão Geral do Projeto

2.1 Finalidade e Objetivos do Projeto
 
O projeto propõe-se desenvolver um sistema que permita ao usuário (professores) realizar correção
automatizado de testes de múltipla escolha, permitindo a divulgação rápida dos resultados
para os alunos, incluindo os processos para elaboração de questões, impressão e gerenciamento de suas turmas. Estima-se gerar economia de tempo nesta atividade docente e assim proporcionar ao educar a possibilidade de melhora de sua qualidade profissional e de vida.  

2.2 Suposições e Restrições

O desenvolvimento do projeto possui restrição de prazo. A data de entrega final esta prevista para o dia 30 de outubro de 2019.

Além disso, existem entregas parciais nas seguintes datas:
* Entrega 1 - dia 28 de agosto de 2019;
* Entrega 2 - dia 18 de setembro de 2019;
* Entrega 3 - dia 09 de outubro de 2019

2.3 Produtos do Projeto

O projeto possui os seguintes artefatos:

* [Documento de Visão](https://github.com/julianoscordeiro/Projeto-ACA/wiki/Documento-de-Vis%C3%A3o);
* [Documento de Arquitetura de Software](https://github.com/julianoscordeiro/Projeto-ACA/wiki/Documento-de-Arquitetura-de-Software);
* [Diagrama de Casos de Uso](https://github.com/julianoscordeiro/Projeto-ACA/issues/24);
* [Especificação de Casos de Uso](https://github.com/julianoscordeiro/Projeto-ACA/issues/24);
* [Modelo de Banco de Dados](https://github.com/julianoscordeiro/Projeto-ACA/issues/25);
* Manual de usuário

2.4 Evolução do Plano de Desenvolvimento de Software

Este plano será atualizado a cada ação desenvolvida no projeto.

3. Organização do Projeto

Esta seção descreve a organização do desenvolvimento do projeto.

3.1 Estrutura Organizacional

A estrutura de trabalho foi planejada de maneira que cada desenvolvedor possa contribuir no desenvolvimento aproveitando seus conhecimentos e suas aptidões, mesmo assim foi definido que a equipe trabalharia sempre em conjunto nas atividades, tanto de programação quanto de documentação e planejamento. O aluno Fernando Barbosa ficou com a responsabilidade de desenvolvimento do _back-end_ e o discente Juliano Cordeiro tem sob sua responsabilidade planejamento, revisão e documentação. Ambos os alunos são responsáveis por desenvolver o _front-end_.

3.2 Papéis e Responsabilidades

Pessoa | Papel
------ | -----
Juliano Cordeiro | Agile Modeler, Escritor técnico, Desenvolvedor e Tester
Fernando Barbosa | Agile Modeler, Gerente de Configuração, Desenvolvedor e Tester

4. Processo de Gerenciamento

4.1 Estimativas do Projeto


Prazo | 76 dias
----- | -------
Data inicial: | 14/08/2019
Data final: | 30/10/2019

4.2 Plano do Projeto

O projeto está dividido em quatro partes, conforme as entregas parciais. Estas partes foram divididas conforme a necessidade de implementação dos casos de uso e envolve a elaboração do _back-end_ e _front-end_ em simultâneo, bem como a documentação envolvida. Cada parte possui as tarefas a serem executadas para cada entrega (_Issues_) afim de desenvolver o sistema no prazo estabelecido.


4.2.1 Plano de Fase

Parte | Casos de Uso | Objetivos | Data de início | Data de Fim
-------- | ------------ | --------- | -------------- | -----------
[01](https://github.com/julianoscordeiro/Projeto-ACA/projects/1) | Autenticação | Criar sistema de autenticação de usuário; Criar um template default; Iniciar documentação; definir ferramentas de desenvolvimento | 14/08/19 | 28/08/19
[02](https://github.com/julianoscordeiro/Projeto-ACA/projects/2) | UC01 UC02 | Criar listagem de questões do usuário; Criar opção para criar novas questões; Criar menu de opções das questões: buscar, visualizar, excluir, editar; Criar listagem de provas; Criar acesso para criar nova prova; Criar menu de opções das provas: buscar, visualizar, excluir, editar; Criar formulário de criação de provas; Criar listagem de questões; Criar busca de questão; Criar menu de opções das questões: visualizar, adicionar, remover | 28/08/19 | 18/09/19
[03](https://github.com/julianoscordeiro/Projeto-ACA/projects/3) | UC03 UC04 UC05 | Criar listagem de turmas; Criar menu de opções de turmas: adicionar provas, imprimir provas, excluir, editar e inserir alunos, buscar; Criar formulário de turma; Criar listagem de alunos; Criar menu de opções de alunos: excluir, editar, adicionar; Criar importação de listagem de alunos; Criar formulário de aluno; Criar listagem de provas; Criar menu de opções de alunos: visualizar, adicionar, remover, buscar; Criar formulário da prova e valores de questão; Criar opção embaralhar prova; Criar listagem de provas; Criar menu de opções de alunos: visualizar, adicionar, remover, buscar | 18/09/19 | 09/10/19
[04](https://github.com/julianoscordeiro/Projeto-ACA/projects/4) | UC06 UC07 UC08 |Criar [Prototipagem 1](https://user-images.githubusercontent.com/53874458/63641765-2b8da380-c68a-11e9-94e3-ad2667ec9cab.png); [Prototipagem 2](https://user-images.githubusercontent.com/53874458/63641771-3811fc00-c68a-11e9-9ddf-79ff49f9cf7f.png); [Prototipagem 3](https://user-images.githubusercontent.com/53874458/63641776-43fdbe00-c68a-11e9-9c06-05e30f49a284.png); [Prototipagem 4](https://user-images.githubusercontent.com/53874458/63641788-845d3c00-c68a-11e9-8bb4-fbe6748538c2.png) | 09/10/19 | 30/10/19

4.2.2 Recursos do Projeto

O Recurso Humano do projeto possui dois membros:

* Fernando Barbosa, aluno do curso técnico em desenvolvimento do IFSC Campus Tubarão - fernando.b10@aluno.ifsc.edu.br;
* Juliano Cordeiro, aluno do curso técnico em desenvolvimento do IFSC Campus Tubarão - juliano.c01@aluno.ifsc.edu.br;

4.3 Controle e Monitoramento do Projeto

A execução das atividades de cada entrega serão gerenciados através de [issues](https://github.com/julianoscordeiro/Projeto-ACA/issues) no repositório do GitHub. Cada parte do desenvolvimento esta divida em não iniciado, in progress (em desenvolvimento) e done (concluído), que conterão os issues.

No inicio do projeto o desenvolvimento estava utilizando uma branch para cada caso de uso, posteriormente esta parte foi revista e melhorar organizada, criando então a branch develop para elaboração do Prova Pro. No fim de cada etapa é realizado um commit para branch Master.

Gerenciamento de Riscos:

O quadro abaixo mostra os riscos no desenvolvimento do projeto, a probabilidade de ocorrer, impacto e qual ação tomar se ocorrer o contratempo.

Classificação de probabilidade (Alta, Média, Baixa) | Classificação de impacto (Alto, Médio, Baixo) | Impacto e Descrição do Risco |  Ação a ser tomada
-- | -- | -- | -- 
Baixa	| Alto | Membro da equipe sair do projeto | Integração e motivação da equipe | Redesignar atividades do membro desistente
Média | Alto | Atraso no desenvolvimento das atividades | Realocar atividades considerando o tempo no cronograma

Gerenciamento de Configuração:

Descrição | Nome
--------- | ------------
Desenvolvimento do Sistema | [Visual Studio Code](https://code.visualstudio.com/)
Framework | [Framework PHP Laravel 5.8](https://laravel.com/docs/4.2)
Tema para View | [Blk](https://demos.creative-tim.com/blk-design-system/docs/1.0/getting-started/quick-start.html)
Gerenciamento de Banco de Dados | [Mysql Workbench](https://www.mysql.com/products/workbench/)
Modelo de Documentação | [Template]( https://www.dca.ufrn.br/~anderson/FTP/dca0120/modelodocarquiteturasoftware.doc.)