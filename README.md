# Stack-com-AWS-CloudFormation
Stack com AWS CloudFormation
uma Stack é uma coleção de recursos AWS que você decide gerenciar como uma entidade única e coesa. 
Ao criar uma Stack a partir de um Template (modelo YAML ou JSON), o CloudFormation provisiona todos os recursos descritos no arquivo de forma coordenada, garantindo que o conjunto funcione como planejado.
CiClo sa STack
 A) Criação:	Cria a Stack, provisionando todos os recursos do Template.
 B) Atualização	Modifica a Stack com um novo Template ou novos Parâmetros.
 C)Exclusão	Deleta a Stack, removendo todos os recursos nela contidos.


Uma Stack pode ser organizada em Stacks menores, e existem diferentes tipos 
 A) Foundation/Network: usada para	VPC, Subnets, Gateways.
 B) Application: usada para	EC2, Load Balancers, Target Groups.
 C) Data	RDS, DynamoDB, S3 Buckets (com DeletionPolicy: Retain). 

Stacks aninhadas permitem reutilizar componentes comuns (como modelos de rede) em múltiplos Templates.
StackSets são conjuntos de Stacks, eles permitem implantar o mesmo recurso em diferentes contas AWS 
