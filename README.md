# Laboratório AWS - Módulo Intermediário

Atividade avaliativa da Trilha de Desenvolvimento em Provimento de Serviços Computacionais.

**Aluno:** Léo Queiroz de Lima

**Região AWS:** US East (N. Virginia) - `us-east-1`

## Objetivo

Configurar manualmente, pelo Console Web da AWS, um ambiente de rede e computação com uma instância EC2 acessível pela internet via SSH.

## Arquitetura implementada

```mermaid
flowchart LR
    Internet --> IGW[Internet Gateway]
    IGW --> RT[Tabela de rotas<br/>0.0.0.0/0]
    RT --> Subnet[Sub-rede pública<br/>10.0.1.0/24]
    Subnet --> SG[Security Group<br/>SSH 22 - IP /32]
    SG --> EC2[EC2 t3.micro<br/>Amazon Linux 2]
```

| Recurso | Configuração |
| --- | --- |
| VPC | `vpc-lab` - `10.0.0.0/16` |
| Sub-rede pública | `subnet-publica-lab` - `10.0.1.0/24` |
| Internet Gateway | `igw-lab`, associado à VPC |
| Tabela de rotas | Rota `0.0.0.0/0` para o Internet Gateway |
| Security Group | SSH TCP/22 permitido somente para o IP autorizado (`/32`) |
| EC2 | Amazon Linux 2, tipo `t3.micro` |
| Autenticação | Par de chaves SSH `chave-lab-aws` |

O tipo `t3.micro` foi utilizado porque estava qualificado para o nível gratuito da conta durante a execução da atividade.

## Resultado

A instância foi iniciada na VPC e sub-rede configuradas, recebeu endereço IPv4 público e foi acessada com sucesso por SSH. Os comandos `hostname` e `cat /etc/os-release` confirmaram a conexão remota e o uso do Amazon Linux 2.

## Entrega

- [PDF completo com relatório e evidências](output/Entrega_Completa_AWS_Leo_Queiroz_de_Lima.pdf)
- [Relatório técnico em PDF](output/report/Relatorio_Ambiente_AWS_Leo_Queiroz_de_Lima.pdf)
- [Relatório técnico editável em Word](output/report/Relatorio_Ambiente_AWS_Leo_Queiroz_de_Lima.docx)

## Evidências

1. [VPC criada](evidencias/01-vpc-criada.png)
2. [Sub-rede pública](evidencias/02-sub-rede-publica.png)
3. [Internet Gateway associado](evidencias/03-internet-gateway.png)
4. [Tabela de rotas](evidencias/04a-tabela-de-rotas.png)
5. [Associação da sub-rede](evidencias/04b-associacao-sub-rede.png)
6. [Security Group](evidencias/05-security-group.png)
7. [Instância EC2 executando](evidencias/06-instancia-ec2-executando.png)
8. [AMI Amazon Linux 2](evidencias/06b-ami-amazon-linux-2.png)
9. [Acesso SSH funcionando](evidencias/07-acesso-ssh.png)

## Segurança

A chave privada `.pem` não faz parte deste repositório. O `.gitignore` impede o versionamento de chaves, arquivos temporários e configurações locais.
