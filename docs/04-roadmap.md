# 04 — Roadmap do laboratório

## Implementado / praticado

- [x] Servidor de virtualização Proxmox VE
- [x] VM Ubuntu Server
- [x] Diagnóstico de rede, gateway e DNS
- [x] Administração Linux e SSH
- [x] Serviço systemd e consulta de logs
- [x] Docker e Docker Compose
- [x] Aplicação multicontainer com Nginx, Flask e PostgreSQL; containers em execução e endpoint `/equipamentos` respondendo (11/11/2026)
- [x] Observação de volumes persistindo após remoção dos containers
- [x] Templates Jinja2 com Ansible e reexecução idempotente (changed=0), registrados em 19–20/11
- [x] Proxmox vmbr0 VLAN-aware e vmbr1 isolada criadas (novembro)
- [x] VM102 ubuntu-server-03 criada e VM103 OPNsense iniciada
- [x] AWS CLI 2.42.5 e autenticação AWS STS com perfil lab-aws (região us-east-1)
- [x] Terraform 1.17.2 instalado no Ubuntu Server
- [x] `terraform validate` e `terraform plan` aprovados (29/11)
- [x] `terraform apply` criou VPC `10.20.0.0/16` e duas subnets (30/11)
- [x] Route tables pública/privada e associações criadas por Terraform (02/12)
- [x] NACLs pública e privada com associações às respectivas subnets verificadas pela AWS CLI (02/12)
- [x] OPNsense: política BLOCK_LAN_TO_MANAGEMENT e exceção SSH comprovadas em testes (01/12)
- [x] AWS Free Plan e orçamento de alerta AWS-LAB-ZERO-SPEND configurados
- [x] Ansible Core 2.16.3 e SSH por chave para segunda VM Ubuntu Server (13/11/2026)
- [x] Playbook Ansible de instalação do Nginx executado sem falhas; HTTP 200 OK validado
- [x] Zabbix Server monitorando três Ubuntu (VMs 100/101/102; ZBX verde) em 15/12
- [x] Proxmox VE by HTTP integrado à API via PVEAuditor (110/112 itens coletados) em 16/12
- [x] Dashboard Zabbix com métricas CPU, RAM, filesystem, status de seis VMs do laboratório e indicadores de alertas

## Próximas etapas (não concluídas)

- [ ] Revisar e publicar arquivos Compose, Nginx e Flask sem segredos
- [ ] Validar healthchecks e ordem de dependências dos serviços
- [ ] Comprovar persistência do PostgreSQL e procedimento de backup/restauração
- [ ] Ampliar testes e evidências do Docker Compose
- [ ] Investigar os 2 itens não coletados pelo template Proxmox VE by HTTP
- [ ] Testar disparo/recuperação de alertas Zabbix em cenários controlados
- [ ] Definir e revisar políticas de retenção e histórico de monitoramento
- [ ] Revisar e publicar playbook real e inventário sanitizado do Ansible
- [x] Executar/validar página HTML personalizada com template Jinja2 no Nginx
- [x] Confirmar idempotência do playbook (changed=0 na reexecução observada)
- [ ] Publicar código Ansible revisado e ampliar automações
- [x] Região dos recursos AWS confirmada como `us-east-2` (zona `us-east-2a`)
- [x] Aplicações Terraform e existência de VPC/subnets/route tables confirmadas
- [x] Regras específicas WireGuard no Security Group e NACL aplicadas por Terraform (11/12); auditoria completa ainda pendente
- [x] Último `terraform plan` sem alterações após as regras WireGuard
- [x] WireGuard instalado no Ubuntu local, com chaves e `wg0.conf` preparados (interface inativa)
- [ ] Auditar as demais regras das NACLs e Security Groups
- [x] Internet Gateway e rota pública `0.0.0.0/0` para IGW confirmados na AWS
- [ ] Estimar custos e validar a configuração da futura EC2 WireGuard antes da criação
- [x] OPNsense: teste pontual de bloqueio LAN→gerenciamento, exceção SSH e HTTPS externo
- [ ] Auditar regras, DNS e NAT do OPNsense em todos os segmentos
- [ ] Testar políticas de segurança, gateway e conectividade real da AWS; revisar custos de novos recursos
- [ ] Provisionar EC2 WireGuard `t3.micro` (Ubuntu 24.04, 8 GiB) — **não criada**
- [ ] Configurar peer AWS, ativar `wg0` local e testar handshake 10.30.0.2 ↔ 10.30.0.1
- [ ] Revisar roteamento, forwarding, source/destination check e segurança da VPN
- [ ] Validar integração híbrida entre Proxmox e AWS (ainda não implantada)
- [ ] Diagramas revisados e portfólio de publicações no LinkedIn

## Critério de conclusão de cada etapa

Uma etapa só será marcada como validada quando houver descrição de ambiente, procedimento, comandos explicados, resultado de teste e evidências sanitizadas.
