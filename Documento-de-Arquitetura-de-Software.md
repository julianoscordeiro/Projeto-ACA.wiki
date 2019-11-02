**Histórico da Revisão**

Data | Versão | Descrição | Autor
---- | ------ | --------- | -----
16/09/2019 | 1.0 | Criação do documento | Juliano Cordeiro
17/09/2019 | 1.1 | Formatação do Documento; Itens 1, 2, 3, 4, 5, 7, 8, 9 | Juliano Cordeiro
18/10/2019 | 1.2 | Atualização do Banco de Dados; Itens 6, 7 | Juliano Cordeiro
02/11/2019 | 1.3 | Atualização do Banco de Dados; Itens 7 | Juliano Cordeiro

**1. Introdução**

1.1 Finalidade

Este documento detalha a arquitetura utilizada no desenvolvimento do sistema Prova Pro.

1.2 Escopo 

A documentação trata da implementação arquitetura do sistema no desenvolvimento. Tem como base os diagramas de casos de uso, os diagramas de classe, a visão lógica do sistema com o detalhamento da arquitetura MVC (Model-View-Controller).

1.3 Visão Geral

O presente documento está dividido em:

* Introdução
* Representação da Arquitetura
* Restrição de Arquitetura e Metas
* Visão de Casos de Uso
* Visão Lógica
* Visão de Implementação
* Visão de Dados
* Tamanho e Desempenho
* Qualidade

1.4 Referências

[Diagrama de Caso de Uso](https://user-images.githubusercontent.com/53874458/65055545-be49f700-d945-11e9-911c-db25cba79631.png)

[Uma pausa no Laravel para entender a arquitetura MVC](http://www.mundointerativo.com/2017/09/08/how-learn-mvc-architecture-design-patterns/)

**2. Representação da Arquitetura**

![MVC padrão Laravel](https://user-images.githubusercontent.com/53874458/65046673-7328e780-d937-11e9-9a05-8fadf119bd0c.png)

A imagem mostra o funcionamento da arquitetura MVC aplicada no framework Laravel, quando o usuário acessa o sistema.

1. O Browser faz uma solicitação para o URL e o pedido atinge o Laravel router, estrutura obtém a rota correta.
2. O Router mapeia o URL atribuindo a um Controller, para a manipulação da solicitação interagindo com o modelo.
3. O Model retorna dados para a ação da Controller.
4. A Controller, passa os dados para a View.
5. A View renderiza e retorna a página para os usuários no navegador.

**3. Restrições de Arquitetura e Metas**

A arquitetura definida:

O sistema deverá ser desenvolvido usando [Laravel](https://laravel.com), um framework escrito na linguagem PHP com base no padrão de arquitetura MVC (Model-View-Controller). 

**4. Visão dos Casos de Uso**

Os [casos de uso](https://user-images.githubusercontent.com/53874458/65055951-74addc00-d946-11e9-8168-e40e607623fc.png) expandidos:
* CRUD UC01 – [Manter Questão](https://github.com/julianoscordeiro/Projeto-ACA/issues/24#issuecomment-532278606).
* CRUD UC02 – [Manter Provas](https://github.com/julianoscordeiro/Projeto-ACA/issues/24#issuecomment-532278760).
* CRUD UC03 – [Manter Turmas](https://github.com/julianoscordeiro/Projeto-ACA/issues/24#issuecomment-532280683).
* CRUD UC04 – [Manter Alunos](https://github.com/julianoscordeiro/Projeto-ACA/issues/24#issuecomment-532284481).
* UC05 – [Adicionar Provas](https://github.com/julianoscordeiro/Projeto-ACA/issues/24#issuecomment-532285357).
* CRUD UC06 – [Manter Correção de Provas](https://github.com/julianoscordeiro/Projeto-ACA/issues/24#issuecomment-532286385).
* CRUD UC07 - [Cadastrar respostas do gabarito](https://github.com/julianoscordeiro/Projeto-ACA/issues/24#issuecomment-532287346).
* rep UC08 – [Visualizar Relatórios de Notas](https://github.com/julianoscordeiro/Projeto-ACA/issues/24#issuecomment-532288798).

**5. Visão Lógica**

[MVC](https://user-images.githubusercontent.com/53874458/65059727-e721ba80-d94c-11e9-9cca-c6e70ce962d0.png)

5.1 Visão Geral

A camada de View é responsável pelo front-end, estabelecendo a comunicação entre o usuário e a aplicação. A comunicação acontece apenas com a _Controller_, através de requisições.

A camada Controller processa as ação do sistema. É uma ponte de ligação entre a _Model_ e a _ View_, ela interpreta os eventos que acontecem na View, e opera e valida os dados que estão na _Model_, estabelecendo a comunicação com o database que armazena estes dados no banco de dados.

A camada de Model representa os dados da aplicação, é onde ocorre o tratamento da escrita, validação e leitura dos dados. A _Model_, armazena se necessário os dados no database, e se comunica com a _Controller_ quando houver necessidade de exibição.

Routes esta camada que reconhece URLs e direciona a uma Controller especifica.

5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

**6. Visão de Implementação**

6.1 Model

Como pode ser observado cada tavela do banco de dados tem um Model correspondente que é utilizado para a interação com essa tabela. Através dos models se realiza a busca e inserção de dados nas tabelas do banco de dados atraves do Eloquent, que é um ORM que vem em conjunto com o Laravel. Estes arquivos encontram-se na pasta app/.

6.2 View

As views estão centralizadas em uma pasta, com exceção dos documentos de autenticação de acesso ao sistema. Encontram-se na pasta resources/views/auth e home. Nestas duas pastas contem-se os arquivos utilizados para a renderização da views.

O Laravel possui um sistema completo de templates, BLADE, que permite, além de outras funcionalidades, o uso de herança e sub-views.

6.3 Controller

As controllers surgem por demanda, a medida que as classes de model são criadas, as classes de controller como o próprio nome diz funcionam como controladoras das requisições da View sobre os dados das models. Encontram-se na pasta app/http/controllers.

O sistema de rotas mapea a requisições HTTP para as áreas do sistema responsáveis por tratá-las, localizadas na pasta routes/.

**7. Visão de Dados**

7.1 Modelo Lógico

Diagrama de banco de dados, feito na ferramenta [MySQL Workbench](https://www.mysql.com/products/workbench/).

![Banco de Dados - Prova Pro](https://user-images.githubusercontent.com/53874458/68070550-b35cf180-fd4e-11e9-8ae7-549725b9a2da.png)

**8. Tamanho e Desempenho**

O objetivo do sistema é fazer com que o máximo de usuários consigam acessar a aplicação e utilizar suas funcionalidades de forma rápida, afim de otimizar o tempo gasto com correção e elaboração de provas. Porem, os fatores de desempenho dependem do servidor hospedeiro.

**9. Qualidade**

Com a definição da arquitetura dividida em três partes principais a aplicação, utilizando o padrão MVC, a manutenção do software se tomar mais simples, pois a estrutura facilita a localização dos trechos de códigos, sendo uma boa solução para o modelo de aplicação web a desenvolver.


