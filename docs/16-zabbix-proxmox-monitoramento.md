# 16 — Monitoramento do Proxmox VE e Ubuntu com Zabbix

**Atualização registrada:** 17/12/2026  
**Estado:** monitoramento dos servidores Ubuntu e integração Proxmox via API funcionando; dois itens do template HTTP ainda exigem avaliação.

## Objetivo

Implantar monitoramento de infraestrutura de laboratório com **Zabbix**, reunindo estado dos hosts Linux, métricas do Proxmox VE e disponibilidade das máquinas virtuais.

## Ambiente

- Host de virtualização: **Proxmox VE** (interface web e API).
- Servidor Zabbix: instalado em uma VM do laboratório Ubuntu, com migração de endereço registrada em **15/12/2026**.
- Hosts Ubuntu monitorados: **VMs 100, 101 e 102**; indicadores ZBX verdes na verificação relatada.
- Integração do hypervisor: template **`Proxmox VE by HTTP`** consumindo dados da API Proxmox.
- Componente de API/credenciais: **PVEAuditor**, usado para autenticação/consulta (segredos e identificadores omitidos).

## Resultados confirmados

### Servidores Ubuntu

Três hosts Ubuntu foram cadastrados e identificados com indicador **ZBX verde**, demonstrando a comunicação de monitoramento no momento do teste. A verificação atual foi feita após a mudança do endereço do Zabbix Server.

### Proxmox via API

- Integração com a API autenticada e operacional.
- Template `Proxmox VE by HTTP` coletando **110 de 112 itens** informados.
- Entre as métricas observadas: **CPU, RAM, filesystem raiz e estado das VMs**.
- Dashboard montado com indicadores, gráficos e alertas.
- Seis VMs pertencentes ao escopo do laboratório apareceram como **running** na consulta registrada.
- A **VM 201** foi identificada como fora do escopo do laboratório, devendo ser excluída das interpretações de saúde do projeto, sem necessidade de alterá-la.

**Limitação:** 110/112 significa que dois itens não foram confirmados como coletados corretamente; a documentação **não** afirma monitoramento 100% completo nem enumera as VMs além das explicitamente registradas.

## Arquitetura lógica

```text
                          Zabbix Server
                         (VM do laboratório)
                           /             \
                          /               \
                  Hosts Ubuntu           Proxmox VE API
                 VMs 100, 101, 102      "Proxmox VE by HTTP"
                   ZBX verde                  |
                                    CPU / RAM / filesystem
                                     estados das VMs
                                             |
                                        Dashboard
                                    Gráficos e alertas
```

A visualização corresponde ao **escopo da coleta**, e não prova que cada alerta foi disparado ou testado em uma condição real de falha.

## Testes e critérios de aceitação

| Teste | Resultado documentado |
| --- | --- |
| Hosts Ubuntu no Zabbix | 3 hosts com indicador ZBX verde |
| Autenticação e coleta Proxmox | Integração API funcionando |
| Itens coletados pelo template | 110/112 (2 para investigar) |
| Métricas do host | CPU, memória e root filesystem visíveis |
| Descoberta/estado das VMs | 6 VMs do laboratório em `running` |
| Dashboard | Criado com painéis/gráficos/alertas |
| Disparo e recuperação real de todos os alertas | Ainda não validado |
| Teste de resiliência, histórico e retenção | Ainda não validado |

## Próximos passos

- [x] Integrar três hosts Linux ao Zabbix.
- [x] Integrar Proxmox VE ao Zabbix via HTTP API.
- [x] Criar dashboard com gráficos e indicadores.
- [ ] Investigar os **2 itens** não coletados e registrar a causa.
- [ ] Validar gatilhos, limiares de alerta e recuperação em testes controlados.
- [ ] Revisar retenção/histórico e capacidade do Zabbix.
- [ ] Capturar telas com dados internos e chaves ocultados.
- [ ] Documentar scripts, templates e procedimentos de instalação quando forem disponibilizados com segurança.

## Segurança e publicação

Não publicar tokens do Proxmox/API, macros secretas do Zabbix, senhas, identificadores de autenticação, endereços internos, URLs administrativas, MACs ou dados empresariais. Este documento utiliza apenas descrições e contagens sanitizadas.
