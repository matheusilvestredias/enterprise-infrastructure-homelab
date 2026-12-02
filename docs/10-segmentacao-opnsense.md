# 10 — Segmentação de rede e implantação inicial do OPNsense

**Atualização:** 02/12/2026  
**Status:** bridges e interfaces preparadas; políticas de bloqueio LAN→gerenciamento, exceção SSH e HTTPS externo testadas em 01/12. Validação abrangente de NAT, DNS e VPN ainda pendente. Veja [testes de firewall](14-opnsense-politicas-validacao.md).

## Objetivo

Estudar redes virtualizadas, VLANs, roteamento inter-redes e firewall no ambiente Proxmox, com implantação experimental do OPNsense.

## Evidências registradas no laboratório

- A bridge `vmbr0` foi alterada para modo VLAN-aware (`vlan_filtering 1`) sem perda relatada de acesso ao Proxmox e às VMs existentes.
- A bridge `vmbr1` foi criada como uma rede isolada, sem porta física conectada.
- Foi criada a VM `102` (`ubuntu-server-03`), para ampliar os testes de infraestrutura.
- Foi criada a VM `103` para OPNsense, com a interface WAN na `vmbr0` e a LAN na `vmbr1`.
- O processo de instalação do OPNsense foi iniciado, com disco virtual de 32 GB e registro de instalação UFS e configuração de swap de 8 GB.

**Limitação:** preparar interfaces e iniciar a instalação do firewall **não prova** que regras de filtragem, NAT, DNS ou comunicação entre segmentos já estejam funcionais. As bridges têm papéis diferentes: VLAN-aware não significa que VLANs já estejam configuradas e isoladas.

## Topologia lógica (parcial)

```text
Rede física / switch
        |
       nic3
        |
     vmbr0 (VLAN-aware)
        |                      vmbr1 (sem NIC física)
        |                        |
   VMs da rede              LAN virtual de testes
        |                        |
        +-- VM103 OPNsense ------+
              WAN        LAN
```

## Comandos úteis de verificação (não alteram configuração)

```bash
ip -d link show vmbr0
bridge link
qm list
qm config 103
```

- `ip -d link show vmbr0`: exibe detalhes da interface, incluindo características de bridge e filtragem por VLAN.
- `bridge link`: mostra interfaces conectadas às bridges Linux.
- `qm list`: lista VMs, seus IDs e estados atuais.
- `qm config 103`: consulta os recursos e placas virtuais definidos para a VM do firewall.

## Próximas validações

- [x] Confirmar inicialização e funcionamento do OPNsense em testes de firewall.
- [ ] Verificar WAN e LAN, endereçamento e roteamento.
- [x] Testar regra de bloqueio LAN→gerenciamento e exceção SSH (01/12); auditoria das demais regras pendente.
- [ ] Testar NAT e DNS entre os segmentos previstos.
- [ ] Documentar a configuração de VLANs reais, se implantadas.
- [ ] Publicar evidências sem IPs reais, MACs, credenciais ou chaves.
