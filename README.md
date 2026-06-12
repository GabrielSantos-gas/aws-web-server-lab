# AWS Web Server Lab

## Objetivo

Criar uma infraestrutura básica na AWS utilizando boas práticas de rede e segurança.

## Arquitetura

* VPC: 10.0.0.0/16
* Sub-rede Pública: 10.0.2.0/24
* Sub-rede Privada: 10.0.1.0/24
* Internet Gateway
* Route Tables
* Security Groups
* Ubuntu 26.04 LTS
* Apache Web Server

## Arquitetura de Rede

Internet
↓
Internet Gateway
↓
VPC (10.0.0.0/16)
↓
Public Subnet (10.0.2.0/24)
↓
EC2 Ubuntu + Apache

Private Subnet (10.0.1.0/24)
(Reservada para futuros bancos de dados)

## Recursos Implementados

### VPC
![VPC](screenshots/vpc.png)
Criação manual de uma VPC com CIDR 10.0.0.0/16.

### Sub-redes
![Subnets](screenshots/subnets.png)
![Subnets](screenshots/subnets1.png)

* Public Subnet: 10.0.2.0/24
* Private Subnet: 10.0.1.0/24

### Internet Gateway

Internet Gateway criado e associado à VPC para permitir acesso externo aos recursos da sub-rede pública.

### Route Tables

#### Route Table Pública

* 10.0.0.0/16 → local
* 0.0.0.0/0 → Internet Gateway

#### Route Table Privada

* 10.0.0.0/16 → local

![EC2](screenshots/ec2-running.png)

Instância Ubuntu 26.04 LTS criada na sub-rede pública.

### Security Groups

#### Inbound

* SSH (22) → Meu IP
* HTTP (80) → 0.0.0.0/0

## Testes Realizados

### Teste de Conectividade

* ping para internet
* apt update

Resultado: Sucesso

### Servidor Web
![Apache](screenshots/apache-working.png)

Instalação do Apache:
![Apache](screenshots/install-apache.png)
sudo apt update
sudo apt install apache2 -y

Resultado: Página padrão Apache acessível via navegador.

## Problema Encontrado

O servidor Apache não estava acessível externamente.

### Diagnóstico

A porta HTTP (80) não estava liberada no Security Group.

### Solução

Adicionada regra:

HTTP | TCP | 80 | 0.0.0.0/0

Após a correção o servidor tornou-se acessível pela internet.



## Aprendizados

Durante este laboratório foram praticados:

- Criação de VPC personalizada
- Configuração de sub-redes públicas e privadas
- Associação de Route Tables
- Configuração de Internet Gateway
- Gerenciamento de Security Groups
- Implantação de instância EC2 Ubuntu
- Instalação e configuração do Apache
- Troubleshooting de conectividade de rede 

---------------------------------------------------------------------------------------------------


# Projeto 2 - Integração EC2 e Amazon RDS PostgreSQL

## Objetivo

Implementar uma arquitetura de duas camadas utilizando uma instância EC2 para hospedagem da aplicação e um banco de dados PostgreSQL gerenciado pelo Amazon RDS em sub-redes privadas.

## Arquitetura

Internet

↓

Internet Gateway

↓

Public Subnet (EC2 Ubuntu + Apache)

↓

Private Subnets (Amazon RDS PostgreSQL)

## Recursos Utilizados

* Amazon VPC
* Sub-redes Públicas e Privadas
* Internet Gateway
* Route Tables
* Security Groups
* Amazon EC2 Ubuntu
* Apache Web Server
* Amazon RDS PostgreSQL
* DB Subnet Group

## Configurações Implementadas

### EC2

* Instância Ubuntu criada em sub-rede pública
* Apache instalado e configurado
* Acesso HTTP liberado na porta 80

### RDS PostgreSQL

* Banco criado em sub-redes privadas
* Public Access desabilitado
* Comunicação permitida apenas pela VPC
* Porta PostgreSQL (5432) liberada entre EC2 e RDS

![RDS](screenshots/AmazonRDSPostgreSQL.png)

## Testes Realizados

### Teste de Conectividade

Verificação da comunicação entre EC2 e RDS:

```bash
nc -zv ENDPOINT_RDS 5432
```

Resultado:

```text
Connection succeeded
```
![Connection](screenshots/connection-RDS.png)


### Teste de Conexão PostgreSQL

```bash
psql -h ENDPOINT_RDS -U usuario -d postgres
```

Resultado:

Conexão realizada com sucesso ao banco PostgreSQL hospedado no Amazon RDS.


## Resultado Final

Arquitetura funcional com servidor web hospedado em EC2 e banco de dados PostgreSQL executando em Amazon RDS privado, seguindo boas práticas básicas de separação entre camada de aplicação e camada de banco de dados.
