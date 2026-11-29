# Enterprise Infrastructure Homelab

> Laboratório prático de Infraestrutura de TI, Linux, virtualização, redes e containers, com evolução planejada para observabilidade, automação e Cloud.

## Visão geral

Este repositório documenta a construção progressiva de um ambiente de estudo com servidor físico, **Proxmox VE**, **Ubuntu Server** e **Docker**. O objetivo é demonstrar competências práticas de administração de sistemas, troubleshooting e documentação técnica.

**Status:** em desenvolvimento. **Última atualização (29/11/2026):** documentação da segmentação de rede/OPNsense e da preparação da AWS atualizada. AWS CLI 2.42.5, Terraform 1.17.2 e autenticação AWS via perfil `lab-aws` confirmados. A infraestrutura híbrida ainda não foi interligada; testes de roteamento, firewall e DNS entre segmentos também permanecem pendentes.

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
- **Cloud e IaC (preparação):** AWS CLI com autenticação validada em `us-east-1`; Terraform instalado; orçamento de gastos configurado. Integração híbrida ainda pendente.
- **Próximos estudos:** monitoramento, provisionamento seguro com Terraform, integração AWS e validação de segmentação.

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

## Como ler este projeto

Cada documento separa **atividade realizada**, **verificação** e **próximas atividades**. Comandos são acompanhados de explicações, mas devem ser adaptados ao próprio ambiente antes de executar.

## Evidências e segurança

As capturas de tela e logs serão adicionados em `evidencias/` após revisão. **Não publicar** senhas, tokens, chaves SSH privadas, arquivos `.env`, IPs corporativos, números de série nem dados de terceiros. Configurações compartilhadas devem usar valores fictícios.

## Autor

Projeto de estudos e portfólio técnico de **Matheus Silvestre de Oliveira Dias**.

---

*Documentation in Portuguese. English summary: A practical infrastructure homelab featuring Proxmox, Ubuntu Server, Linux administration, SSH, Docker Compose, Flask, PostgreSQL and persistent volumes; Ansible automation across two Ubuntu VMs; AWS CLI and Terraform prepared; future phases include monitoring, cloud provisioning and hybrid connectivity.*
