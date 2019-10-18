**Histórico da Revisão**

Data | Versão | Descrição | Autor
---- | ------ | --------- | -----
28/08/2019 | 1.0 | Introdução; Item 5.3 | Juliano Cordeiro
16/09/2019 | 1.1 | Formatação do documento; Itens 1, 2, 3, 5 e 6 | Juliano Cordeiro
18/10/2019 | 1.1 | Atualização ; Itens 3, 6 | Juliano Cordeiro

**1. Introdução**

Este documento objetiva, analisar e definir os recursos para o desenvolvimento do sistema Prova Pro. Para isso, serão necessários a elaboração de alguns artefatos como principais necessidades dos usuários ou dos envolvidos, requisitos funcionais e planejamentos das iterações necessários para atender os usuários na utilização da aplicação.

1.1 Finalidade

Esse projeto será desenvolvido pelos discentes Fernando Barbosa e Juliano Cordeiro do curso técnico em Desenvolvimento de Sistema do Instituto Federal de Santa Catarina, campus Tubarão, na disciplina Projeto Integrador II. A finalidade é apresentar e descrever as características gerais e motivações para o desenvolvimento do sistema Prova Pro.

1.2 Escopo

O Prova Pro permite ao professor criar questões de múltipla escolha e, partir delas, elaborar provas para suas turmas. Além de administrar seus bancos de questões e provas, poderá corrigir os exames pelo sistema. Pela plataforma também poderá criar e gerenciar suas turmas. 

1.3 Visão Geral

Este documento será utilizado para organizar as informações para as atividades futuras do trabalho em desenvolvimento. Irá conter informações do contexto, funcionalidades e características do projeto.

**2. Posicionamento**

2.1 Descrição do Problema

Problemática proposta pelo professor José Pedro Simão para auxiliar docentes em suas atividades de elaboração e correção de provas.

Problema | Tempo e esforço gasto na atividade de correção e elaboração de avaliações.
-------- | -----------------------------
Afeta | Docentes em geral.
Impacto | Desgaste fisico e mental do professor devido a atividade desgastante de elaborar e corrigir avaliações, serviços muitas vezes executados extraclasse fora da cargo horária semanal de trabalho do professor. Gasto de tempo que poderiam ser utilizados de outra maneira, como planejamento de aula, que melhorariam a qualidade do ensino. 
Solução | Uma plataforma web gratuito que auxilie o professor a elaborar provas para suas turmas e corrigi-las. 

**3. Descrições dos Envolvidos e Usuários**

3.1 Resumo dos Envolvidos

Nome | Descrição
---- | ---------
Docentes | Profissionais que utilizarão do sistema para gerir suas provas e corrigi-las.
Desenvolvedores | Profissionais da área que implementarão o projeto escrito produzindo o sistema projetado nos documentos posteriores.

3.2 Resumo dos Usuários

Nome | Descrição
---- | ---------
Usuário em geral | Educadores que ministram variadas disciplinas ou quem tenha interesse em utilizar as funcionalidades do sistema.
Administradores do Sistema | Responsáveis por manter o sistema.

3.3 Principais Necessidades dos Usuários ou dos Envolvidos

Necessidade | Prioridade | Preocupações | Situação Atual
----------- | ---------- | ------------ | ----------
Acessar o sistema | Baixa | Criar sistema de autenticação de usuário; Criar um template default | Tela inicial, de registro e login concluídas; Para entrega final verificar a funcionalidade recuperar e-mail e senha
Gerenciar questões | Media | Criar listagem de questões do usuário; Criar opção para criar novas questões; Criar menu de opções das questões: buscar, visualizar, excluir, editar |  verificar funcionalidades e front end  
Gerenciar provas | Media | Criar listagem de provas; Criar acesso para criar nova prova; Criar menu de opções das provas: buscar, visualizar, excluir, editar; Criar formulário de criação de provas; Criar listagem de questões; Criar busca de questão; Criar menu de opções das questões: visualizar, adicionar, remover | Para entrega final verificar funcionalidades e front end
Gerenciar turmas e alunos | Alta | Criar listagem de turmas; Criar menu de opções de turmas: adicionar provas, imprimir provas, excluir, editar e inserir alunos, buscar; Criar formulário de turma; Criar listagem de alunos; Criar menu de opções de alunos: excluir, editar, adicionar; Criar importação de listagem de alunos; Criar formulário de aluno | Para entrega final verificar funcionalidades e front end
Adicionar provas a turmas | Alta | Criar listagem de provas; Criar menu de opções de alunos: visualizar, adicionar, remover, buscar; Criar formulário da prova e valores de questão; Criar opção embaralhar prova; Criar listagem de provas; Criar menu de opções de alunos: visualizar, adicionar, remover, buscar | Para entrega final verificar funcionalidades e front end
Gerenciar Correções | Alta | Criar [Prototipagem 1](https://user-images.githubusercontent.com/53874458/63641765-2b8da380-c68a-11e9-94e3-ad2667ec9cab.png); [Prototipagem 2](https://user-images.githubusercontent.com/53874458/63641771-3811fc00-c68a-11e9-9ddf-79ff49f9cf7f.png); [Prototipagem 3](https://user-images.githubusercontent.com/53874458/63641776-43fdbe00-c68a-11e9-9c06-05e30f49a284.png); [Prototipagem 4](https://user-images.githubusercontent.com/53874458/63641788-845d3c00-c68a-11e9-8bb4-fbe6748538c2.png) | A desenvolver

**4. Ambiente do Usuário**

O sistema será implementado e testado em um servidor web, onde poderá ser acessado de qualquer navegador com acesso a internet.

**5. Visão Geral do Sistema**

5.1 Perspectiva do Sistema

O sistema tem como objetivo auxiliar as atividades docentes do professor para que o mesmo possa elaborar suas provas, imprimi-las e aplica-las em suas turmas, corrigindo-as posteriormente pela plataforma.

5.2 Suposições e Dependências

Para a utilização do sistema é necessário conexão com internet. Apesar de possuir orientação de uso, o usuário necessita ter um conhecimento mínimo de uso de computador e sobre elaboração de questões, provas e lista de alunos. 

5.3 Ferramentas, Licenciamento e Instalação

As tecnologias utilizadas no desenvolvimento do sistema são open-source ou suas versão gratuitas.

Descrição | Nome
--------- | ------------
Desenvolvimento do Sistema | [Visual Studio Code](https://code.visualstudio.com/)
Framework | [Framework PHP Laravel 5.8](https://laravel.com/docs/4.2)
Tema para View | [Blk](https://demos.creative-tim.com/blk-design-system/docs/1.0/getting-started/quick-start.html)
Gerenciamento de Banco de Dados | [Mysql Workbench](https://www.mysql.com/products/workbench/)
Modelo de Documentação | [Template]( https://www.dca.ufrn.br/~anderson/FTP/dca0120/modelodocarquiteturasoftware.doc.)

**6. Requisitos Funcionais do Sistema**

6.1 Lista de Requisitos

6.1.1 Requisitos de acesso

* RF 01: O Sistema deve solicitar e-mail e senha para acesso.

RNF 01.02: Não efetuar acesso se o usuário não estiver cadastrado.

RNF 01.01: Não efetuar acesso se e-mail ou senha informados forem inválidos.

* RF 02: O Sistema deve permitir o cadastro de usuários.

RNF 02.01: O sistema possui apenas um tipo de usuário.

* RF 03: O sistema deve possuir na tela inicial orientação de uso e acesso às opções.

6.1.2 Requisitos relacionados ao gerenciamento de questões

* RF 04: Sistema deve permitir o cadastro de questões.

RNF 04.01: A questão deve ter no máximo 5 alternativas.

RNF 04.02: A questão deve ter apenas uma alternativa correta.

RNF 04.03: A questão é disponibilizada para uso em provas apenas com todos os dados informados.

* RF 05: O Sistema deve permitir a inserção de imagem em questões.

* RF 06: O Sistema deve conter um banco de questões do usuário.

6.1.3 Requisitos relacionados ao gerenciamento de turmas

* RF 07: O Sistema deve permitir o cadastro de turmas.

RNF 07.01: A turma poderá ser criada sem cadastrar alunos.

* RF 08: O Sistema deve conter um banco de turmas do usuário.

* RF 09: O Sistema deve permitir o cadastro de alunos.

* RF 10: O Sistema deve permitir a importação lista de alunos.

* RF 11: O Sistema deve conter um banco de alunos do usuário.

6.1.4 Requisitos relacionados ao gerenciamento de provas

* RF 12: O Sistema deve permitir o cadastro de provas.

* RF 13: O Sistema deve conter um banco de provas do usuário.

* RF 14: O Sistema deve permitir a vinculação de prova e turma.

RNF 14.01: Uma prova pode ser vinculada a mais de uma turma.

* RF 15: O Sistema deve permitir a emissão de provas.

RNF 15.01: A prova por ser impressa ou salva no formato PDF.

6.1.5 Requisitos relacionados a correção de provas

* RF 16: O Sistema deve permitir a importação de imagem.

* RF 17: O Sistema deve permitir o cadastro de gabaritos.

* RF 18: O Sistema deve permitir a correção de gabaritos.

* RF 19: O Sistema deve calcular notas de provas.

6.1.6 Requisitos suplementares

* RS 01: O Sistema deve operar via interface web.

* RS 02: As senhas dos usuários jamais devem ser visíveis, nem mesmo para administradores.





