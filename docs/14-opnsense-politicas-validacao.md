# 14 — OPNsense: segmentação e validação de regras de firewall

**Atualização:** 02/12/2026  
**Estado:** roteamento e políticas de firewall testadas em laboratório; VPN híbrida AWS ainda pendente.

## Cenário

Proxmox VE mantém uma rede de gerenciamento (bridge `vmbr0`) e uma rede de testes isolada (`vmbr1`). OPNsense foi instalado como máquina virtual, com interface WAN na primeira bridge e LAN na segunda.

## Evidências de 01/12/2026

- Backup da configuração do OPNsense salvo, conforme confirmação durante a atividade.
- Regra `BLOCK_LAN_TO_MANAGEMENT` aplicada para impedir trânsito indevido da rede de testes para a área de gerenciamento.
- Do cliente da LAN, um `ping` ao endereço de gerenciamento do Proxmox enviou 4 pacotes e recebeu 0; log do OPNsense indicou bloqueio.
- Foi mantida exceção de acesso SSH autorizada do cliente de testes ao Ubuntu Server de administração, porta TCP 22.
- Requisição HTTPS externa retornou `HTTP/2 200`, demonstrando saída funcional para esse teste.
- Tráfego TCP/25 externo foi bloqueado conforme regra padrão registrada no log (`Default deny / state violation rule`).
- Teste anterior havia mostrado TCP/8006 bloqueado, enquanto ICMP ao Proxmox estava permitido; a política foi aprimorada posteriormente para bloquear também o ICMP do cliente à gerência.

**Escopo da conclusão:** os testes acima comprovam comportamentos pontuais da política no momento da verificação. Não comprovam auditoria completa de todas as interfaces, aplicações ou segmentos.

## Topologia lógica

```text
Proxmox
├── vmbr0: rede de gerenciamento / upstream
│    ├── serviços administrativos
│    └── OPNsense WAN
└── vmbr1: rede de testes isolada
     └── OPNsense LAN
          └── Cliente Ubuntu de testes

Política observada:
Cliente LAN -> gerenciamento: BLOQUEADO (ICMP testado)
Cliente LAN -> SSH administrativo específico: PERMITIDO (TCP/22)
Cliente LAN -> HTTPS externo: FUNCIONAL (resposta HTTP/2 200)
```

Os IPs reais dos hosts e endereços de origem foram omitidos do documento público.

## Relação com AWS

O **OPNsense** desempenha função semelhante à combinação de firewall/roteador local. Na AWS, o desenho usa **Security Groups** (firewall stateful por interface), **Network ACLs** (listas stateless por sub-rede) e **Route Tables** (roteamento lógico por sub-rede). Essas funções não são equivalentes 1:1 ao appliance, mas ajudam a comparar controles de tráfego nas duas arquiteturas.

## Próximas etapas

- [x] Confirmar funcionamento inicial das interfaces e navegação HTTPS em cenário de teste.
- [x] Implantar regra de bloqueio de LAN para gerenciamento e observar bloqueio nos logs.
- [x] Confirmar exceção SSH autorizada.
- [ ] Revisar todas as regras, aliases e ordem de avaliação com evidências sanitizadas.
- [ ] Documentar procedimento de restauração do backup e teste controlado.
- [ ] Confirmar DNS, NAT e roteamento para todos os segmentos previstos.
- [ ] Implementar VPN/site-to-site e validar conectividade privada com AWS.
