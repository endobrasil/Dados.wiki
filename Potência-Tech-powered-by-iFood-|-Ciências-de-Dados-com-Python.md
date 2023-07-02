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

