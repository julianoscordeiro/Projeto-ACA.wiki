**Histórico da Revisão**

Data | Versão | Descrição | Autor
---- | ------ | --------- | -----


**1. Introdução**

Este documento objetiva, analisar e definir os recursos para o desenvolvimento do sistema Prova Pro. Para isso, serão necessários a elaboração de alguns artefatos como descrição de caso de uso, diagrama de sequencia e planejamentos das iterações, necessários para atender os usuários (docentes) na utilização da aplicação.

1.1 Finalidade

Esse projeto será desenvolvido pelos discentes Fernando Barbosa e Juliano Cordeiro do curso técnico em Desenvolvimento de Sistema do Instituto Federal de Santa Catarina, campus Tubarão. A finalidade é apresentar as principais características e motivações para o desenvolvimento dessa aplicação, descrever os atributos gerais do sistema.

1.2 Escopo

O Prova Pro permite ao professor criar questões de múltipla escolha e, partir delas, elaborar provas para suas turmas. Além de administrar seus bancos de questões e provas, poderá corrigir os exames pelo sistema, alem de poder criar e gerenciar suas turmas. 

1.3 Visão Geral

Este documento será utilizado para organizar as informações para as atividades futuras do trabalho em desenvolvimento. Irá conter informações do contexto do projeto, funcionalidades e características organizadas neste para facilitar o desenvolvimento do projeto.

**2. Posicionamento**

2.1 Descrição do Problema

Problemática proposta pelo professor José Pedro Simão para auxiliar docentes em suas atividades de elaboração e correção de provas.

Problema | Tempo e esforço gasto na atividade de correção e elaboração de avaliações.
-------- | -----------------------------
Afeta | Docentes em geral.
Impacto | Desgaste fisico e mental do professor devido a esta atividade desgastante, além de serviços extraclasse fora da cargo horária semanal de trabalho do professor. Gasto de tempo que poderiam ser utilizados de outra maneira, como planejamento de aula, que melhorariam a qualidade do ensino. 
Solução | Uma plataforma web gratuito que auxilie o professor a elaborar provas para suas turmas e corrigi-las. 

**3. Descrições dos Envolvidos e Usuários**

3.1 Resumo dos Envolvidos

Nome | Descrição
---- | ---------
Docentes | Profissionais que utilizarão do sistema para gerir suas provas e corrigi-las.
Desenvolvedores | Profissionais da área que implementarão o projeto escrito, que irão produzir o sistema projetado nos documentos posteriores.

3.2 Resumo dos Usuários

Nome | Descrição
---- | ---------
Usuário em geral | Educadores que ministram variadas disciplinas ou quem tenha interesse em utilizar as funcionalidades do sistema.
Administradores do Sistema | Responsáveis por manter o sistema.

3.3 Principais Necessidades dos Usuários ou dos Envolvidos

Necessidade | Prioridade | Preocupações | Situação Atual
----------- | ---------- | ------------ | ----------
Acessar o sistema | Alta | * Criar sistema de autenticação de usuário;
* Criar um template default | Tela inicial, de registro e login criadas; concluir a funcionalidade recupera e-mail e senha
Gerenciar questões | Alta | * Criar listagem de questões do usuário; * Criar opção para criar novas questões; * Criar menu de opções das questões: buscar, visualizar, excluir, editar |  Em desenvolvimento: configurar mostrar imagem em visualizar questão, editar icons  
Gerenciar provas | Alta | * Criar listagem de provas; Criar acesso para criar nova prova; * Criar menu de opções das provas: buscar, visualizar, excluir, editar; * Criar formulário de criação de provas; Criar listagem de questões; * Criar busca de questão; Criar menu de opções das questões: visualizar, adicionar, remover | Em desenvolvimento: Criar busca de questão; Criar menu de opções das questões: visualizar, adicionar, remover 
Gerenciar turmas e alunos | Média | Criar listagem de turmas; Criar menu de opções de turmas: adicionar provas, imprimir provas, excluir, editar e inserir alunos, buscar; Criar formulário de turma; Criar listagem de alunos; Criar menu de opções de alunos: excluir, editar, adicionar; Criar importação de listagem de alunos; Criar formulário de aluno | A desenvolver
Adicionar provas a turmas | Média | * Criar listagem de provas; * Criar menu de opções de alunos: visualizar, adicionar, remover, buscar; * Criar formulário da prova e valores de questão; * Criar opção embaralhar prova; * Criar listagem de provas; Criar menu de opções de alunos: visualizar, adicionar, remover, buscar | A desenvolver
Gerenciar Correções | Média | Conforme prototipagem | A desenvolver

4. Ambiente do Usuário

O sistema será implementado e testado em um servidor web, onde poderá ser acessado de qualquer navegador com acesso a internet.

**5. Visão Geral do Sistema**

5.1 Perspectiva do Sistema

O sistema tem como objetivo auxiliar as atividades docentes do professor para que o mesmo possa elaborar suas provas, imprimi-las e aplica-las em suas turmas, corrigindo-as posteriormente pela plataforma.

5.2 Suposições e Dependências
Para a utilização do sistema é necessário conexão com internet. Apesar de possuir orientação de uso, o usuário necessita ter um conhecimento mínimo de computação e sobre elaboração de questões, provas e lista de alunos. 

5.3 Licenciamento e Instalação
As tecnologias utilizadas durante o desenvolvimento e utilização do sistema são open-source ou suas versão gratuitas.

Descrição | Nome (Link)
--------- | ------------
Desenvolvimento do Sistema | [Visual Studio Code](https://code.visualstudio.com/)
Framework | [Framework PHP Laravel 5.8](https://laravel.com/)
Tema para View | [Blk](https://demos.creative-tim.com/blk-design-system/docs/1.0/getting-started/quick-start.html)
Gerenciamento de Banco de Dados | [Mysql Workbench](https://www.mysql.com/products/workbench/)

6. Requisitos Funcionais do Sistema

6.1 Tabela de Requisitos


