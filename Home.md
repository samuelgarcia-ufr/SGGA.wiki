Bem-vindo(a) ao SGGA wiki!

# <ins>Sistema Gerenciador de Gastos com Alimentação</ins>

## Problema: 
Apenas utilizar o cartão alimentação na compra do mês não basta para atender todas as necessidades desse mês inteiro, sempre é necessário realizar outras compras e é complicado ficar controlando isso em uma simples planilha.

## Solução: 
E se existir um sistema especializado que recebe seus lançamentos, realiza cálculos simples como soma, diferença e média e ainda faz projeções para os meses seguintes? Esse é o **SGGA**, o **Sistema Gerenciador de Gastos com Alimentação**.

## Requisitos Funcionais(alto nível) 
### O sistema deve:
1. Permitir que o usuário registre suas compras de mercado; 
2. Categorizar os gastos por tipo de alimento ou loja;
3. Exibir um resumo mensal dos gastos;
4. Permitir que o usuário defina metas de gastos;
5. Gerar alertas quando o limite de gastos estiver próximo de ser atingido.

## Histórias de Usuário:
1. Como usuário eu quero registrar minhas compras para poder visualizá-las;
2. Como usuário eu quero classificar meus itens para melhor gerenciamento;
3. Como usuário eu quero visualizar um resumo mensal dos meus gastos para ter um panorama do meu mês;
4. Como usuário eu quero definir minha meta de gastos para alcançar meus objetivos;
5. Como usuário eu quero ser alertado quando estiver próximo do meu limite para evitar ultrapassá-lo.


## Requisitos Não Funcionais(alto nível)
### O sistema deve:
1. Ser acessível por dispositivos móveis;
2. Ser fácil de usar para usuários não familiarizados com tecnologia;
3. Armazenar os dados de forma segura;
4. Funcionar mesmo sem conexão com a internet.


## Veja abaixo o Diagrama de Negócios do Sistema Gerenciador de Gastos com Alimentação

![Imagem do Diagrama de Negócios](https://github.com/samuelgarcia-ufr/SGGA/blob/main/Diagrama%20de%20Neg%C3%B3cios.png)

### Pensar limite para gastos:
O ator de negócio pensa e limita um valor máximo para seus gastos com mercado no mês;

### Registrar compras:
O ator de negócios registra suas compras, por exemplo em uma planilha;

### Separar pagamentos feitos com VA:
Ao registrar, o ator divide as compras feitas com VA e com outros meios de pagamento;

### Somar gastos do mês:
Finalizado o mês, o ator de negócio soma seus gastos registrados;

### Comparar total com limite definido:
Com esse total encontrado, o ator de negócio vai fazer uma comparação com o limite definido lá no início;

### Analisar todos os gastos:
Com essas informações em mão, o ator de negócio fará um balanço do mês para avaliar se os gastos foram corretos, se o limite foi atingido e outras análises possíveis.


## Veja abaixo os Diagramas de Atividades do Sistema Gerenciador de Gastos com Alimentação

![Imagem do Diagrama de Negócios 1](https://github.com/samuelgarcia-ufr/SGGA/blob/main/Diagrama%20de%20atividade.png)
![Imagem do Diagrama de Negócios 2](https://github.com/samuelgarcia-ufr/SGGA/blob/main/Digrama%20de%20Atividades%202.png)

## Veja abaixo o Diagrama de Classes do Sistema Gerenciador de Gastos com Alimentação

![Imagem do Diagrama de Classes](https://github.com/samuelgarcia-ufr/SGGA/blob/main/diagrama_classes.drawio.png)

# Relacionamento das classes:

A classe 'Usuario' é responsável por definir o limite de gastos através da classe 'MetaGasto' e registrar compras utilizando a classe 'Compra';

A classe 'Alerta' é responsável por enviar um alerta para classe 'Usuario' quando o limite for atingido;

A classe 'Compra' conterá itens derivados da classe 'Item' e ao final irá comparar o valor total com a classe 'MetaGasto';

A classe 'Item' será categorizada através da classe 'Categoria'.

