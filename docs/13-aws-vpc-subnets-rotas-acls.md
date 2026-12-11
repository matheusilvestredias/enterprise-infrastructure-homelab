# 13 — AWS: VPC, sub-redes, tabelas de rotas e NACLs

**Atualização:** 02/12/2026  
**Estado:** recursos de rede criados e inspecionados por AWS CLI; conectividade híbrida, Internet Gateway, regras de firewall e NAT ainda não devem ser presumidos.

## Visão geral

O laboratório local Proxmox/Ubuntu passou da etapa de `terraform plan` para o **provisionamento efetivo de recursos de rede na AWS**, com retornos de `terraform apply` e consultas AWS CLI.

**Região efetiva usada nesta etapa:** `us-east-2` (Ohio), zona `us-east-2a`. O perfil AWS CLI teve registros anteriores em `us-east-1`; para os comandos desta etapa, utilizar explicitamente `--region us-east-2`.

## Infraestrutura implantada (dados do laboratório)

| Recurso AWS | Identificação | Rede / estado |
| --- | --- | --- |
| VPC (rede lógica isolada) | `vpc-0083b32cb36c90903` | `10.20.0.0/16` |
| Subnet pública (sub-rede IP) | `subnet-0151133562bb703ae` | `10.20.10.0/24`, `us-east-2a` |
| Subnet privada (sub-rede IP) | `subnet-0c8ce9778f91d39e4` | `10.20.20.0/24`, `us-east-2a` |
| Route Table pública (tabela de roteamento) | `rtb-00dd745866f827a69` / `RT-PUBLICA-LAB` | Associada à subnet pública |
| Route Table privada (tabela de roteamento) | `rtb-063d43f9ae06a8abd` / `RT-PRIVADA-LAB` | Associada à subnet privada |
| Network ACL pública (ACL de sub-rede) | `NACL-PUBLICA-LAB` | Associação com subnet pública confirmada via AWS CLI |
| Network ACL privada (ACL de sub-rede) | `NACL-PRIVADA-LAB` | Associação com subnet privada confirmada via AWS CLI |

**Nota:** IDs e CIDRs listados são recursos de laboratório, não credenciais. Identificadores de conta AWS, tokens, ARNs de sessão e arquivos de estado Terraform não são incluídos.

## Evidências de provisionamento

- Retorno de `terraform apply` na etapa inicial: **3 recursos adicionados**; VPC e duas sub-redes presentes na consulta posterior.
- Verificação posterior: `terraform plan` retornou **No changes** para o conjunto então gerenciado.
- Retorno de `terraform apply` na etapa de tabelas de rotas e associações: **4 recursos adicionados**.
- Consulta AWS CLI confirmou as duas route tables e suas associações.
- Consulta AWS CLI `describe-network-acls` confirmou NACL pública na subnet pública e NACL privada na subnet privada; uma NACL adicional sem associação apareceu na listagem.

### Rotas atualmente comprovadas

Nas duas route tables, foi confirmada somente a rota local `10.20.0.0/16 -> local`. Embora uma subnet se chame **pública**, **não há evidência de rota padrão para Internet Gateway** nesta inspeção. Uma subnet só funciona como pública para tráfego à Internet quando a topologia e suas rotas permitirem; o nome não basta.

**Não inferir:** regras de entrada/saída das NACLs, regras de Security Groups, NAT Gateway, Internet Gateway funcional, EC2 operando ou VPN/site-to-site configurada. A evidência de NACL confirma associação, **não** sua política.

## Topologia lógica confirmada

```text
AWS — us-east-2 / us-east-2a
VPC 10.20.0.0/16
├── Subnet pública 10.20.10.0/24
│   ├── RT-PUBLICA-LAB: 10.20.0.0/16 -> local
│   └── NACL-PUBLICA-LAB (associada; regras a verificar)
└── Subnet privada 10.20.20.0/24
    ├── RT-PRIVADA-LAB: 10.20.0.0/16 -> local
    └── NACL-PRIVADA-LAB (associada; regras a verificar)

Proxmox on-premises: integração privada com AWS NÃO comprovada.
```

## AWS ↔ infraestrutura tradicional (on-premises)

| AWS | Equivalente funcional aproximado |
| --- | --- |
| VPC | Rede lógica isolada com endereçamento e controle de tráfego |
| Subnet | Sub-rede IP; pode representar segmento associado a VLAN |
| Route Table | Tabela de roteamento de um roteador ou dispositivo L3 |
| Network ACL (NACL) | ACL stateless aplicada à fronteira da sub-rede |
| Security Group | Firewall stateful aplicado às interfaces dos recursos |
| Internet Gateway | Saída/entrada de Internet na borda da rede, mediante roteamento e políticas |
| Terraform | Provisionamento de infraestrutura por configuração declarativa |

## Comandos de auditoria (somente leitura)

```bash
aws ec2 describe-vpcs --vpc-ids vpc-0083b32cb36c90903 --profile lab-aws --region us-east-2
aws ec2 describe-subnets --filters Name=vpc-id,Values=vpc-0083b32cb36c90903 --profile lab-aws --region us-east-2
aws ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-0083b32cb36c90903 --profile lab-aws --region us-east-2
aws ec2 describe-network-acls --filters Name=vpc-id,Values=vpc-0083b32cb36c90903 --profile lab-aws --region us-east-2
```

- `aws ec2 describe-vpcs`: consulta VPCs (redes virtuais).
- `describe-subnets`: consulta sub-redes da VPC.
- `describe-route-tables`: consulta rotas e associações com subnets.
- `describe-network-acls`: consulta ACLs de rede, entradas e associações.
- `--filters Name=vpc-id,Values=...`: limita resultados à VPC desejada.
- `--profile lab-aws`: usa o perfil de autenticação escolhido.
- `--region us-east-2`: força a região da infraestrutura e evita confusão com a configuração anterior em `us-east-1`.

## Próximas validações

- [x] Criar VPC e duas sub-redes por Terraform.
- [x] Aplicar route tables e respectivas associações.
- [x] Confirmar as associações de NACLs por AWS CLI.
- [ ] Auditar as **regras** das NACLs (entrada e saída).
- [ ] Conferir Security Groups e seus ingressos/egressos.
- [ ] Identificar gateways, rotas e eventual saída para a Internet; não criar recursos com custo sem revisão.
- [ ] Verificar o estado Terraform real e preservá-lo fora do GitHub público.
- [ ] Implementar e testar conexão segura da AWS com o Proxmox.

## Atualização posterior — 11/12/2026

**Este capítulo preserva o histórico de 02/12.** Depois daquela inspeção, o Internet Gateway foi associado à VPC e a rota pública `0.0.0.0/0` para o IGW foi confirmada como ativa. Também foram aplicadas regras específicas de WireGuard em Security Group e NACL via Terraform, com último `terraform plan` sem mudanças. **Nenhuma instância EC2 WireGuard ou túnel ativo foi confirmado.** O estado mais recente, as restrições e as próximas etapas estão em [15 — Preparação WireGuard na AWS](15-wireguard-aws-preparacao.md).
