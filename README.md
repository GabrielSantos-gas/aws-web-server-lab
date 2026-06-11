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
* EC2 Ubuntu 26.04 LTS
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

Criação manual de uma VPC com CIDR 10.0.0.0/16.

### Sub-redes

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

### EC2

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

Instalação do Apache:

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

## Próximos Passos

* Implementar RDS PostgreSQL na sub-rede privada
* Configurar NAT Gateway
* Implementar Load Balancer
* Configurar Auto Scaling
* Implementar monitoramento com CloudWatch
