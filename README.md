# Enterprise Infrastructure Homelab

> Laboratório prático de Infraestrutura de TI, Linux, virtualização, redes e containers, com evolução planejada para observabilidade, automação e Cloud.

## Visão geral

Este repositório documenta a construção progressiva de um ambiente de estudo com servidor físico, **Proxmox VE**, **Ubuntu Server** e **Docker**. O objetivo é demonstrar competências práticas de administração de sistemas, troubleshooting e documentação técnica.

**Status:** em desenvolvimento. **Última atualização (17/12/2026):** Zabbix integrado a três VMs Ubuntu e ao Proxmox VE via API/PVEAuditor, com dashboard de métricas e estados de seis VMs do laboratório. O template HTTP coletou 110/112 itens; dois itens precisam de investigação. A implantação AWS WireGuard continua na fase de preparação, sem EC2 ou túnel confirmado.

## Arquitetura atual (simplificada)

```text
Servidor físico
└── Proxmox VE (hypervisor)
    └── VM Ubuntu Server
        ├── Rede TCP/IP e SSH
        ├── Administração Linux (usuários, grupos, permissões)
        ├── Serviço systemd e logs
        └── Docker + Docker Compose
            ├── Nginx (proxy reverso)
            ├── Flask (API Python)
            └── PostgreSQL (banco e volume)


    └── Ansible Core 2.16.3 (nó de controle)
        └── SSH → segunda VM Ubuntu Server
            └── Nginx 1.24.0 (HTTP 200 OK)

    └── VM103 OPNsense (em implantação)
        ├── WAN: vmbr0 (VLAN-aware)
        └── LAN: vmbr1 (bridge isolada)

Histórico anterior: Nginx e Apache em containers independentes (outubro/2026).
```

> Diagrama lógico: não representa todos os equipamentos, portas ou segmentos de rede. Endereços IP, dados corporativos e credenciais foram omitidos deliberadamente.

## Tecnologias

- **Virtualização:** Proxmox VE, máquinas virtuais
- **Sistemas operacionais:** Ubuntu Server, Linux
- **Rede:** IPv4, gateway, DNS, SSH
- **Administração Linux:** contas, grupos, permissões, systemd e journalctl
- **Containers:** Docker, Docker Compose, Nginx, Apache (experimento anterior), Flask e PostgreSQL
- **Automação de configuração:** Ansible Core, inventário, playbooks, SSH por chave e Nginx remoto
- **Segmentação e segurança:** OPNsense, bridges Linux, VLAN-aware, interfaces WAN/LAN
- **Templates:** Jinja2 e idempotência Ansible
- **Cloud e IaC (em desenvolvimento):** AWS CLI e Terraform; VPC `10.20.0.0/16`, subnets `10.20.10.0/24` e `10.20.20.0/24`, Internet Gateway e rota pública, tabelas e regras SG/NACL para UDP 51820 em `us-east-2`. WireGuard local preparado, **EC2/túnel VPN ainda pendentes**.
- **Monitoramento (em funcionamento):** Zabbix Server, três Ubuntu monitorados (VMs 100/101/102), Proxmox VE by HTTP via API/PVEAuditor, CPU/RAM/filesystem/estado das VMs e dashboards (110/112 itens coletados).
- **Próximos estudos:** auditoria dos dois itens restantes do template Zabbix, testes de alertas, provisionamento seguro AWS e integração híbrida.

## Documentação

| Documento | Conteúdo |
| --- | --- |
| [Visão geral do ambiente](docs/01-ambiente.md) | Componentes, escopo e arquitetura |
| [Administração Linux e SSH](docs/02-linux-ssh.md) | Comandos explicados e verificações |
| [Docker e Compose](docs/03-docker-compose.md) | Serviços e persistência de dados |
| [Roadmap](docs/04-roadmap.md) | Implementações atuais e planejadas |
| [Proxmox e Ubuntu Server](docs/05-proxmox-ubuntu.md) | Inventário, topologia, comandos e validações pendentes |
| [Guia de evidências](docs/06-evidencias.md) | Checklist de capturas e cuidados com dados sensíveis |
| [Testes de conectividade e HTTP](docs/07-validacao-conectividade-containers.md) | Ping, DNS e respostas HTTP dos containers |
| [Aplicação Flask + PostgreSQL + Nginx](docs/08-flask-postgresql-nginx.md) | Arquitetura multicontainer, testes e próximos passos |
| [Ansible e Nginx remoto](docs/09-ansible-nginx.md) | Automação validada em segunda VM Ubuntu e HTTP 200 OK |
| [Segmentação e OPNsense](docs/10-segmentacao-opnsense.md) | Bridges, VM 103 e validações pendentes de firewall |
| [AWS e infraestrutura híbrida](docs/11-aws-fundamentos-infra-hibrida.md) | CLI, autenticação, Terraform, custos e plano de integração |
| [Terraform e plano de subnet](docs/12-terraform-planejamento-subnet.md) | Histórico da fase de planejamento e posterior aplicação |
| [VPC, subnets, rotas e NACLs AWS](docs/13-aws-vpc-subnets-rotas-acls.md) | Recursos criados, associações verificadas e próximos testes |
| [Políticas de firewall OPNsense](docs/14-opnsense-politicas-validacao.md) | Bloqueios e exceção SSH validados em testes |
| [AWS e WireGuard — preparação](docs/15-wireguard-aws-preparacao.md) | IGW, rota pública, SG/NACL, WireGuard local e próximos passos da EC2 |
| [Zabbix e Proxmox — monitoramento](docs/16-zabbix-proxmox-monitoramento.md) | Três Ubuntu, API Proxmox, dashboard e 110/112 itens monitorados |

## Evolução — novembro de 2026

### Automação de configuração (19–20/11)

- Uso de templates Jinja2 com Ansible para gerar uma página dinâmica no Nginx da VM101.
- Página servida com informações do sistema Ubuntu Server 24.04 e memória.
- Reexecução do playbook com `changed=0`, confirmando idempotência nessa execução.

### Segmentação de rede e firewall (24/11)

- Bridge `vmbr0` confirmada como VLAN-aware (`vlan_filtering 1`).
- Bridge `vmbr1` criada e ativa, sem interface física associada.
- VM103 criada para OPNsense, com WAN em `vmbr0` e LAN em `vmbr1`.
- Instalação UFS em disco virtual de 32 GB, com configuração de swap de 8 GB registrada.

**Próximas validações:** concluir configuração das interfaces, testar conectividade entre segmentos, regras de firewall, roteamento, NAT e resolução DNS. Não há confirmação de funcionamento integral desses recursos nesta etapa.

## Preparação para Cloud — 29/11/2026

- AWS CLI **2.42.5**, autenticação de sessão STS comprovada e perfil `lab-aws` em `us-east-1`.
- Terraform **1.17.2** instalado no Ubuntu Server.
- AWS Free Plan com alerta/orçamento `AWS-LAB-ZERO-SPEND` e consulta de custo zerado em novembro no momento registrado.
- **Não implementado:** conexão privada, VPN ou roteamento do homelab Proxmox para uma VPC na AWS.

## Evolução de IaC — 29/11 a 01/12/2026

- Terraform `validate`: configuração válida.
- Terraform `plan`: proposta de criação da subnet privada `10.20.20.0/24` em `us-east-2a`.
- Região do perfil AWS registrada como `us-east-1`: configuração efetiva do provider requer revisão.
- **Ainda não comprovado:** `terraform apply`, subnet criada na conta AWS ou conexão híbrida funcional.

## Atualização técnica — 02/12/2026

- AWS em `us-east-2`: VPC e duas sub-redes criadas por Terraform; tabelas de rotas públicas/privadas associadas (apenas rota local comprovada); NACLs pública e privada associadas e consultadas pela AWS CLI.
- OPNsense: bloqueio ICMP da LAN de testes para gerenciamento observado nos logs, exceção SSH verificada e teste HTTPS externo bem-sucedido.
- **Ainda pendente:** comprovar regras de entrada/saída AWS, gateway de Internet, VPN Proxmox–AWS e eventual acesso remoto entre ambientes.

## Atualização técnica — 11/12/2026

- Internet Gateway na VPC AWS associado e rota `0.0.0.0/0` ativa na tabela pública.
- Security Group `SG-SERVIDORES-LAB` e NACL com regras UDP para WireGuard restritas ao IPv4 público autorizado do laboratório (/32); Terraform aplicado e último plano sem mudanças.
- WireGuard instalado no Ubuntu local, configuração `wg0.conf` preparada com permissões restritas; interface `wg0` inativa.
- **Pendente:** criar EC2 `t3.micro` (Ubuntu 24.04, disco 8 GiB), configurar peer `10.30.0.1`, ativar peer local `10.30.0.2`, estabelecer e testar a VPN, revisar custos.

## Atualização técnica — 15–17/12/2026

- Zabbix Server reorganizado no laboratório e **três VMs Ubuntu** apresentando indicador ZBX verde (VMs 100, 101 e 102).
- Integração **Proxmox VE by HTTP** via API/PVEAuditor funcionando, com **110 de 112 itens** coletados, incluindo CPU, RAM, filesystem raiz e estado das VMs.
- Dashboard criado com gráficos e alertas; **seis VMs dentro do escopo** do projeto registradas em `running`. Uma VM fora do laboratório (201) foi desconsiderada da análise.
- **Pendente:** investigar os dois itens não coletados e provar os disparos e recuperações de alertas com testes controlados.

## Como ler este projeto

Cada documento separa **atividade realizada**, **verificação** e **próximas atividades**. Comandos são acompanhados de explicações, mas devem ser adaptados ao próprio ambiente antes de executar.

## Evidências e segurança

As capturas de tela e logs serão adicionados em `evidencias/` após revisão. **Não publicar** senhas, tokens, chaves SSH privadas, arquivos `.env`, IPs corporativos, números de série nem dados de terceiros. Configurações compartilhadas devem usar valores fictícios.

## Autor

Projeto de estudos e portfólio técnico de **Matheus Silvestre de Oliveira Dias**.

---

*Documentation in Portuguese. English summary: A practical infrastructure homelab featuring Proxmox, Ubuntu Server, Linux administration, SSH, Docker Compose, Flask, PostgreSQL and persistent volumes; Ansible automation across two Ubuntu VMs; AWS networking provisioned through Terraform (VPC, subnets, route tables, NACL associations), OPNsense firewall policies tested; Internet Gateway and WireGuard firewall rules configured through Terraform; local WireGuard setup prepared, EC2 peer and hybrid VPN not deployed; Zabbix monitors three Ubuntu hosts and Proxmox VE through HTTP API with a dashboard.*
