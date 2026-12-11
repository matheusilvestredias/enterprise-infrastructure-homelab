# 15 — AWS WireGuard: Internet Gateway, regras de rede e preparação da VPN

**Atualização:** 11/12/2026  
**Estado:** rede AWS e políticas preparadas; **EC2 e túnel VPN ainda não criados/ativos**.

## Objetivo

Estabelecer futuramente uma conexão criptografada WireGuard entre o laboratório local Proxmox/Ubuntu e uma instância AWS, usando recursos IaC do Terraform. Esta etapa documenta os pré-requisitos já validados, **não uma VPN funcionando**.

## Infraestrutura AWS confirmada

**Região:** `us-east-2` (Ohio).

| Componente AWS | Configuração | Equivalente aproximado on-premises |
| --- | --- | --- |
| VPC | `10.20.0.0/16` | Rede corporativa lógica isolada |
| Subnet pública | `10.20.10.0/24` | Sub-rede IP com potencial acesso à borda |
| Subnet privada | `10.20.20.0/24` | Segmento interno |
| Internet Gateway | Associado à VPC | Gateway de borda para a Internet |
| Route Table pública | Rota `0.0.0.0/0` para Internet Gateway, além da rota local | Roteamento padrão de saída |
| Route Table privada | Rota local conhecida | Roteamento interno |
| Security Group `SG-SERVIDORES-LAB` | Regra WireGuard UDP `51820` limitada a um IP público /32 do laboratório | Firewall stateful de interface |
| NACL | Regras relacionadas a UDP `51820` (entrada) e UDP `1024-65535` (saída) com escopo /32 | ACL stateless aplicada à sub-rede |

**Importante:** a rota para Internet Gateway e as regras de segurança tornam a infraestrutura apta a testes futuros, mas **não comprovam comunicação com instâncias** — nenhuma EC2 do WireGuard foi criada até esta data.

## Evidência de Terraform

O histórico do laboratório registra um `terraform plan` com **3 recursos a adicionar** para regras de WireGuard (Security Group/NACL). Posteriormente, as regras foram aplicadas e o **último `terraform plan` retornou sem mudanças**. A documentação é baseada nos resultados observados na sessão e não inclui `terraform.tfstate` ou credenciais.

### Observação sobre ACLs stateless

Network ACL (NACL) exige avaliação das regras **de ida e de volta**; abrir entrada UDP 51820 e saída UDP 1024–65535 apenas para um /32 não substitui revisão de regras completas, direção do handshake, associações das subnets ou testes de pacotes. Uma Security Group é stateful, ao contrário da NACL.

## Preparação WireGuard on-premises

- WireGuard local instalado, versão reportada `v1.0.20210914`.
- Chaves geradas e arquivo de configuração `wg0.conf` criado com permissões restritas `600` (**nenhuma chave é publicada**).
- Interface planejada: `wg0` em `10.30.0.2/24` no laboratório local.
- Interface do futuro peer AWS: `10.30.0.1`.
- `wg show` sem sessão ativa e interface `wg0` ainda não levantada no último diagnóstico.

## Topologia planejada versus existente

```text
EXISTENTE
On-premises                       AWS us-east-2
Dell R630 / Proxmox               VPC 10.20.0.0/16
  Ubuntu Server                     |-- subnet pública 10.20.10.0/24
    WireGuard instalado             |-- subnet privada 10.20.20.0/24
    wg0.conf preparado              |-- IGW e rota pública 0.0.0.0/0
    wg0 INATIVO                     '-- SG / NACL para UDP WireGuard

PLANEJADO (NÃO IMPLANTADO)
Ubuntu WG 10.30.0.2  <-- túnel criptografado -->  EC2 WG 10.30.0.1
                                                    Ubuntu 24.04
                                                    t3.micro / 8 GiB
```

## Comandos de auditoria e suas funções

```bash
terraform plan
aws ec2 describe-instances --profile lab-aws --region us-east-2
sudo wg show
ip link show wg0
```

- `terraform plan`: calcula ações propostas a partir do código e estado, **sem aplicar alterações**.
- `aws ec2 describe-instances`: lista instâncias EC2 existentes na região escolhida.
- `--profile lab-aws`: seleciona o perfil de autenticação AWS.
- `--region us-east-2`: consulta especificamente Ohio.
- `sudo wg show`: exibe o estado do WireGuard e os peers/handshakes, caso existam.
- `ip link show wg0`: verifica se a interface de rede WireGuard está criada/ativa; não modifica a configuração.

Não publicar saídas completas sem revisar dados sensíveis. Não inserir em repositório público chaves, `wg0.conf` real, `.tfstate`, `.tfvars` com dados sensíveis ou identificadores de sessão.

## Próximas etapas (sem provisionamento nesta publicação)

- [x] Internet Gateway associado e rota pública configurada.
- [x] Políticas WireGuard no Security Group/NACL aplicadas e `terraform plan` sincronizado.
- [x] WireGuard instalado localmente, par de chaves e configuração inicial preparados.
- [ ] Revisar previamente o custo e a configuração de EC2 t3.micro, Ubuntu 24.04 e disco 8 GiB.
- [ ] Criar a instância EC2 WireGuard em `us-east-2`.
- [ ] Instalar/configurar WireGuard no peer AWS sem publicar chaves.
- [ ] Ativar `wg0` local e configurar peers dos dois lados.
- [ ] Revisar IP forwarding, roteamento, políticas de firewall e source/destination check quando necessários ao desenho de rede.
- [ ] Validar handshake, conectividade entre `10.30.0.2` e `10.30.0.1`, acesso entre redes e logs.
- [ ] Registrar testes e custos efetivos após implantação.

**Conclusão:** a camada de preparação da VPN está avançada, mas **a conexão híbrida AWS ↔ Proxmox não está operacional**.
