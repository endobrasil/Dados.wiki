perdi o que tinha feito antes...


# DESCRIÇÃO
Neste projeto, você terá a oportunidade de criar um Sistema Bancário em Python. O objetivo é implementar três operações essenciais: depósito, saque e extrato. O sistema será desenvolvido para um banco que busca monetizar suas operações. Durante o desafio, você terá a chance de aplicar seus conhecimentos em programação Python e criar um sistema funcional que simule as operações bancárias. Prepare-se para aprimorar suas habilidades e demonstrar sua capacidade de desenvolver soluções práticas e eficientes.

deposito saque e extrato

deposito
   valores positivos
   um usuário
   armazenada em uma variável como valor de cada um

saque
	3 saques diários
	limite de 500 por saque
	se não tiver saldo "Não é possível sacar o dinheiro por falta de saldo"
	exibidos em extrato.

extrato
	listar todos os saques e depositos
	fim da mensagem saldo atual da conta
	apresentados no formato 1500.45 => R$ 1500.4  



https://github.com/endobrasil/EstudoPython/blob/main/dio/sistema_bancario.py

parte dois do desafio anterior, evoluindo a conta, pegou foi viagem o prof...


diferencas do projeto anterior
saque 
keyword only: saldo, valor, extrato, limite, numero_saques, limite_saques
sugestão de retorno: saldo e extrato

depósito
recebe argumento por posição (positional only: saldo, valor, extrato
sugestão retorno: saldo e extrato

extrato
recebe argumentos por posição e nome (positional only e keyword only
argumentos posicionais: saldo, argumentos nomeados: extrato

criando funções para criar uysuário e criar conta corrente, listar contas

criar usuário
armazenados em uma lista

usuário (nome, nascimento, cpf e enredeço)
endereço é uma string com o formato: logradouro - bairro - cidade/sigla e estado
cpf somente números
não pode cadastrar dois usuários com mesmo cpf

contas
armazenadas em lista
conta (agencia, número)
o número é sequencial
número da ag é 0001
o usuários pode ter várias contas, mas uma conta só tem um usuário.


https://github.com/endobrasil/EstudoPython/blob/main/dio/sistema_bancario_1.0.py









e terminado o módulo com desafios...
	


https://academiapme-my.sharepoint.com/:p:/g/personal/renato_dio_me/EfdP8l5MJvRAmiZFTHypmeQBvVQrq0eWF21fgwJW4mO_qA?rtime=CvcCyoh620g
https://github.com/julianazanelatto/mysql_sql_database_specialist

Modelagem de dados e projetos lógicos na prática com sql
   - introdução a bd
      - visão geral de formação sql database specialist
         - modelagem de dados
            - funcional
            - relacional
         - desingn
         - requisitos funcionais e não funcionais        
      - cenário de dados
      - o que são bd
         - significados
         - contexto
         - coerẽncia
         - propósito
      - sgdb
      - modelo de db relacional
      - sgbd mais utilizados
      - a era dos dados
      - novo cenário e novas tecnologias
   - Sistemas de gerenciamento de bd
      - Abordagem de SGBDs versus Abordagem Tradicional
      - Natureza Auto-descritiva da Abordagem de Banco de Dados
      - Isolamento Program/data e Abstração
      - Suporte à Múltiplas Visões dos Dados
      - Compartilhamento de dados e Processamento de Transações Multiusuários
      - Abordagem de banco de dados - Quais são os Atores em Banco de Dados
      - Workers em background - Banco de Dados
      - Vantagens de Utilizar a Abordagem de SGBDs
         - controle de redundância
         - restrinção de acesso
         - provendo persistência
         - backup e recorery
      - Ganhos em utilizar SGBDs
      - Quando não usar SGBDs
         - custo benefício

Modelagem de Dados para Banco de Dados
   Introdução à Modelagem de dados - Parte 1
   Introdução à Modelagem de dados - Parte 2
      UML - fora do sgbd e trás pparadígimas de orientação aobjetos...
   Instalação Mysql Windows
   PostgreSQL Windows
   Instalando MySQL no Ubuntu
   Instalando PostgreSQL no Ubuntu
   Explorando Comandos básicos SQL
      conectando
      mostrar db
      create db
      create tabela
      primary key
      tipos de dados
      select
Arquitetura de Banco de Dados

   Arquitetura de BD: Modelos
      o que é abstrair
   Arquitetura de BD: Esquema, Instâncias e Estados de um BDs
   Three-Schema Architecture
      isolamento data / programa
      catálogo
      views
   Linguagens para SGBD
      DDL
         SDL -> storage
         VDL -> views
      DML
        inserção / recuperação
        procedural -> alto nível (série de conjunto de dados por tempo)
        não procedural -> bixo nível (aplicação)
   Interfaces de SGBDs
   Ambientes e utilities de SGBD
   Arquitetura Modelo Cliente-Servidor
   Classificação de SGBDs
   Considerações Finais

Fundamentos de Modelagem e Projeto de Banco de Dados
      Discursando sobre as características de um Banco de Dados
      Mundo Fechado e mini-mundo
      Álgebra Relacional
      Álgebra Relacional e Projeto de Bando de dados
      Falando sobre Modelagem
      Projeto: Como "nasce" um Banco de Dados?
      Design de BDs - Projeto Conceitual
      Projeto conceitual: Entendendo o passo a passo
      Exemplificando o Projeto Conceitual e Processo
      Implementação: Projeto Lógico e Físico
      Fases de desenvolvimento de BDs e Aplicações
      Aplicação: Modelagem de dados

Modelo de Entidade Relacionamento com Banco de Dados
      Modelo ER: Tipos de Entidades, Chaves e Atributos
      Tipos de Atributos dento do Modelo ER
      O que é a Entidade Fraca no modelo ER?
      Exemplo de modelo conceitual - Company
      Relacionamentos, Papéis e Constraints estruturais
      Constraints de Relacionamentos Binários
      Tipos de Entidades Fracas
      Refinando o Design ER para Company
      Alternativas - UML
      Relacionamentos de Alto Grau
      Exemplificação de Relacionamentos N-ário - Consulta médica
      Exemplificação Relacionamentos N-ários - Curso e Entrevista

Modelo Relacionamento de Entidade Aprimorado com Banco de Dados
   Modelo EER (modelo Enhanced ER)
      1970 - coisa de java
      ERR: novos conceitos semânticos
      Desenvolvida fora do ambiente BDs
      Diagrama ERR
      Entidade => Objetos
         Generalização e Especialização
            superclasse subclasse
         Categoria ou Union Type
   Herança
   Especialização e Generalização
      ai entra a teoria de conjuntos, onde um engenheiro é um empregado, uma secretária também, os elementos do subconjunto pertencem ao conjunto principal
   Generalização vs Especialização
   Constraints de Generalização e Especialização - parte 1
   Hierárquia & Rede de Especialização
   Modelagem de Union Types usando Categorias
   Esquema EER & Definições formais
   Decisão sobre Design de BD & UML
   Terminologias Alternativas - parte 1
   Terminologias Alternativas - parte 2

Modelo Relacional e Mapeamento Relacional com Banco de Dados
   Apresentação do roteiro do curso
   Conceitos de Modelo Relacional: Tupla, Atributo e Relação - Parte 1
      tupla -> linha da tabela, instância
   Conceitos de Modelo Relacional: Tupla, Atributo e Relação - Parte 2
   Conceitos de Modelo Relacional: Cardinalidade, Domínio e Relação
   Conceitos de Modelo Relacional: Conjunto de Tuplas
   Conceitos de Modelo Relacional: Valores Nulos
   Lógica de predicado dentro do mundo de SGBDs
   Constraints do Modelo Relacional
   Constraints Baseadas no Esquema do Banco de Dados
   SGBDs e Esquemas Relacionais
   Integridade Referencial de Entidade e Chaves Estrangeiras
   Mapeamento ER – Relacional
   Mapeamento de Relacionamentos Binários 1:1
   Mapeamento de Relacionamentos Binários 1:N
   Mapeamento de Relacionamentos Binários N:M
   Mapeando atributos para o Modelo Relacional
   Mapeamento de Relacionamentos N-ários
   Mapeando os Componentes do EER – parte 1
   Mapeando os Componentes do EER – parte 2
   Estudo de caso: Mapeando o Esquema Conceitual (ER) para Relacional Dentro do Contexto de Ordem de Serviço
      @-> https://app.diagrams.net/


Primeiros Passos com SQL
   Introdução ao SQL
   Sublinguagens : Classificações de SQL - DDL
   Explorando um Primeiro Exemplo utilizando DDL
   Primeiro Contato com SQL e MySQL
   Considerações sobre o ambiente do SGBD
   Criando meu Primeiro Esquema no MySQL – parte 1
   Criando meu Primeiro Esquema no MySQL – parte 2
   Populando o Banco de Dados do Meu Primeiro Exemplo
   Continuando com as Classificações (DML, DCL e DQL), Statements, Cláusulas, Termos e Esquema
   Definindo o Esquema Relacional de COMPANY Com SQL
   Tipos de dados no MySQL
   Constraints: Especificando Restrições em SQL
   Queries/Insertion com SQL
   Adicionando constraints ao nosso Banco de dados
   Adicionando constraints ao nosso Banco de dados com Alter Table
   Persistindo informações no banco de dados Employee
   Recuperando dados com Queries SQL
   Nomes, Aliasing e Variação de Tuplas – SQL
   Realizando Queries com Alias
   When Good Statements Go Bad
   MySQL e PostgreSQL e suas diferenças

Explorando Queries com SQL
   Explorando os Comandos de DDL – Data Definition Language
      update
      drop
      delete
      alter
   Manipulando o BD com comandos da DDL
      -- comentários...
   Elaborando queries SQL com Expressões
   Submetendo Queries SQL com Expressões ao Banco de dados
      select concat(fname, ' ',lname) as nome_completo, salary, round(salary*0.011,2) as INSS from employee;
   Introdução a operações de conjuntos com SQL
      like % e _
      between
   Mais Expressões e Operações de Conjuntos
   Utilizando operadores Lógicos Like e Between
   Exemplos de mais operadores lógicos
      and
      or      
   Comandos baseados em operações matemáticas: UNION, INTERSECTION & EXCEPT
   Vendo na prática como funcionam as operações matemáticas com SQL
      create table r(a char(2));
      create table s(a char(2));
      insert into r(a) values ('a1'),('a2'),('a2'),('a3');
      insert into s(a) values ('a1'),('a1'),('a2'),('a3'),('a3'),('a4'),('a5'),;
      except -> not in
         select * from s where a not in (select a from r)
         (select distinct r.a from r) union (select distinct s.a from s)
         (select r.a from r) union (select distinct s.a from s)
      intersect
         select distinct r.a from r where r.a in(select s.a from s);
   Nested Queries (Subqueries) com SQL - Parte 1
      comparação por atributos buscados
      nested query - consulta aninhada
      consulta externa e interna
   Nested Queries (Subqueries) com SQL - Parte 2
      exists
      not exists
      unique
   Criando subqueries para recuperar informações no banco de dados
   Segundo exemplo de utilização de Subqueries SQL
   Utilizando Exists, Unique e comparação com conjuntos explícitos em Queries SQL



Criando Queries com Funções e Cláusulas de Agrupamentos
   ORDER BY: Cláusulas de ordenação com SQL
      limit
   Ordenação com SQL utilizando expressões
   Aplicando Ordenação as Consultas de Banco de Dados
   Funções de agregação com SQL
      count
      sum
      min
      max
      average
   GROUP BY: Cláusulas de agrupamento com SQL
   Agrupando registros no Banco de Dados
   Explorando cláusulas de agrupamento com SQL
   Entendendo o HAVING Statement
      having: filtragem dos grupos
   Aplicando a cláusula HAVING ao Banco de Dados
   Review: Reforçando a diferença entre ORDER BY e GROUP BY

Agrupando Registros e Tabelas com Join Statement
   Apresentação inicial do curso
   CASE statement
      case ->when
          ...then -> end
      troca de um valor
      condição para troca
      mapeamento de valores de correspondência
   Agrupamentos com CASE      
   O caso zero/null trick
   Criando Queries com CASE statement
   Entendendo Queries de múltiplas tabelas com JOIN
   Queries com INNER JOIN
   Aplicando JOIN statement ao cenário Employee
   Agrupamento com mais de duas tabelas e JOIN
      o primeiro join cria uma tabela nova e esta nova é que fará o join com o próxima tabela...
   Criando uma Query SQL com JOIN entre três tabelas
   A ordem importa em queries JOIN?
   Nested (Subqueries) com JOIN Statement
   Self JOIN: Mesma tabela em uma Query JOIN
   Comparando condições de Junção e Filtros
   Como utilizar o OUTER JOIN Statement?
   Quando aplicar o LEFT JOIN ou OUTER JOIN
   Entendendo melhor os tipos de JOINs
   Explorando ainda mais NATURAL JOIN
   Referências para estudo


DESCRIÇÃO
Neste desafio, você terá a oportunidade de criar seu primeiro projeto lógico de banco de dados utilizando o MySQL. O objetivo é replicar a modelagem de um banco de dados para um cenário de e-commerce. Prepare-se para aplicar seus conhecimentos em modelagem de banco de dados e traduzir os requisitos do cenário em uma estrutura lógica coerente usando o MySQL.

Descrição do Desafio
Replique a modelagem do projeto lógico de banco de dados para o cenário de e-commerce. Fique atento as definições de chave primária e estrangeira, assim como as constraints presentes no cenário modelado. Perceba que dentro desta modelagem haverá relacionamentos presentes no modelo EER. Sendo assim, consulte como proceder para estes casos. Além disso, aplique o mapeamento de modelos aos refinamentos propostos no módulo de modelagem conceitual.

Assim como demonstrado durante o desafio, realize a criação do Script SQL para criação do esquema do banco de dados. Posteriormente, realize a persistência de dados para realização de testes. Especifique ainda queries mais complexas dos que apresentadas durante a explicação do desafio. Sendo assim, crie queries SQL com as cláusulas abaixo:

Recuperações simples com SELECT Statement
Filtros com WHERE Statement
Crie expressões para gerar atributos derivados
Defina ordenações dos dados com ORDER BY
Condições de filtros aos grupos – HAVING Statement
Crie junções entre tabelas para fornecer uma perspectiva mais complexa dos dados
Diretrizes
Não há um mínimo de queries a serem realizadas;
Os tópicos supracitados devem estar presentes nas queries;
Elabore perguntas que podem ser respondidas pelas consultas;
As cláusulas podem estar presentes em mais de uma query;
O projeto deverá ser adicionado a um repositório do Github para futura avaliação do desafio de projeto. Adicione ao Readme a descrição do projeto lógico para fornecer o contexto sobre seu esquema lógico apresentado.

Objetivo:
[Relembrando] Aplique o mapeamento para o  cenário:

“Refine o modelo apresentado acrescentando os seguintes pontos”

Cliente PJ e PF – Uma conta pode ser PJ ou PF, mas não pode ter as duas informações;
Pagamento – Pode ter cadastrado mais de uma forma de pagamento;
Entrega – Possui status e código de rastreio;
Algumas das perguntas que podes fazer para embasar as queries SQL:

Quantos pedidos foram feitos por cada cliente?
Algum vendedor também é fornecedor?
Relação de produtos fornecedores e estoques;
Relação de nomes dos fornecedores e nomes dos produtos;
Agora é a sua vez de ser o protagonista! Implemente o desafio sugerido pela expert e suba seu projeto para um repositório próprio, com isso, você aumentará ainda mais seu portfólio de projetos no GitHub!

Desafio:
   * Mapeamento do esquema ER para relacional
   * Definição do script SQL para criação do esquema de banco de dados
   * Persistência de dados para teste
   * Recuperação de informações com queries SQL


organizar esta bagaça



Descrição do Desafio
Replique a modelagem do projeto lógico de banco de dados para o cenário de e-commerce. Fique atento as definições de chave primária e estrangeira, assim como as constraints presentes no cenário modelado. Perceba que dentro desta modelagem haverá relacionamentos presentes no modelo EER. Sendo assim, consulte como proceder para estes casos. Além disso, aplique o mapeamento de modelos aos refinamentos propostos no módulo de modelagem conceitual.

Assim como demonstrado durante o desafio, realize a criação do Script SQL para criação do esquema do banco de dados. Posteriormente, realize a persistência de dados para realização de testes. Especifique ainda queries mais complexas dos que apresentadas durante a explicação do desafio. Sendo assim, crie queries SQL com as cláusulas abaixo:

Recuperações simples com SELECT Statement
Filtros com WHERE Statement
Crie expressões para gerar atributos derivados
Defina ordenações dos dados com ORDER BY
Condições de filtros aos grupos – HAVING Statement
Crie junções entre tabelas para fornecer uma perspectiva mais complexa dos dados
Diretrizes
Não há um mínimo de queries a serem realizadas;
Os tópicos supracitados devem estar presentes nas queries;
Elabore perguntas que podem ser respondidas pelas consultas;
As cláusulas podem estar presentes em mais de uma query;
O projeto deverá ser adicionado a um repositório do Github para futura avaliação do desafio de projeto. Adicione ao Readme a descrição do projeto lógico para fornecer o contexto sobre seu esquema lógico apresentado.

Objetivo:
[Relembrando] Aplique o mapeamento para o  cenário:

“Refine o modelo apresentado acrescentando os seguintes pontos”

Cliente PJ e PF – Uma conta pode ser PJ ou PF, mas não pode ter as duas informações;
Pagamento – Pode ter cadastrado mais de uma forma de pagamento;
Entrega – Possui status e código de rastreio;
Algumas das perguntas que podes fazer para embasar as queries SQL:

Quantos pedidos foram feitos por cada cliente?
Algum vendedor também é fornecedor?
Relação de produtos fornecedores e estoques;
Relação de nomes dos fornecedores e nomes dos produtos;
Agora é a sua vez de ser o protagonista! Implemente o desafio sugerido pela expert e suba seu projeto para um repositório próprio, com isso, você aumentará ainda mais seu portfólio de projetos no GitHub!


Apresentando o Desafio de Projeto lògico para banco de dados
	* mapear ER para relacional
	* definir script SQL
	* Persistência de dados para teste
	* recuperação de informações com queries SQL
	~ Apresentou um modelo, que foi construido durante as aulas, aparentemente refinar ele antes de implementar.
Considerações sobre a variação esquema ER
	* aquela questão de pé de galinha, ou uml, visão clássica... mysql workbench
Criando esquema Relacional apartir do esquema conceitual
	* entrou em cada tabela realizando modificações...
Criando o esquema de banco de dados - Script SQL
	* ai o que ela fez o workbench fez os scriptis manualmente...

	* fez exemplos de sql
	selecionou clientes
	* ai pedidos por clientes
	* agrupou, concatenou, contagem, somas, joins... nos sql dela
	*recuperou quantos pedidos foram realizados
	* recuperação de dadidos com produtos associados



https://github.com/endobrasil/Dados/tree/main/dio.iFood

entregar via github
- replicar o que ela fez
- realizar a persistência
- inventar umas queries 
	- o vendendor que mais vendeu
	- somatporio de vendas por vendedor
	produto mais vendido
	- região onde mais se vende

	select
	where
	order by
	having
	junção entre tabelas


Fundamentos e Técnicas de Machine Learning
	Fundamentos de ETL (Extract, Transform, Load) com Python
		* Extract, Transform and Load
	Apresentação
		* Ai como eu sou gostoso
	Introdução para ETL
	Etapas para ETL
	Ferramentas aplicadas para ETL
	Introdução à biblioteca Pandas
	Biblioteca Pandas e suas funções
	Introdução à biblioteca Scikit Learn
	Manipulando Dados com Pandas em Python
	Framework Luigi para ETL com Python
	Encerramento


Introdução ao Machine Learning
	Introdução ao Machine Learning
	Métodos de Machine Learning e suas aplicações
	Machine Learning aplicados em sistemas reais
	Modelos de Machine Learning para Visão Computacional


Redes Neurais Artificiais
	Redes Neurais Artificiais
	Treinamento de uma Rede Neural Artificial
	Classificação: Execução da Rede Neural Artificial

