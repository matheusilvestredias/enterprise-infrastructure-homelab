# 12 — Terraform: validação de configuração de rede AWS

**Última atualização:** 01/12/2026  
**Situação:** configuração local validada e plano gerado; criação de recursos AWS **não confirmada**.

## Objetivo

Preparar um experimento de Infrastructure as Code (IaC) com Terraform, definindo rede virtual e sub-redes na AWS. Na infraestrutura tradicional, uma **VPC** é análoga a um segmento de rede isolado controlado por roteadores, firewalls e políticas de acesso, enquanto uma **subnet** corresponde a uma sub-rede IP dentro dessa topologia.

## Ambiente

- VM `ubuntu-server-01` — Ubuntu Server 24.04.5 LTS sobre Proxmox VE.
- Diretório local do projeto: `~/projetos/aws-home-lab`.
- Terraform **1.17.2**.
- AWS CLI configurada com perfil `lab-aws`.
- Login AWS STS `get-caller-identity` confirmado anteriormente. A região padrão anotada para o perfil era `us-east-1`.

## Evidências observadas na sessão de Terraform (29/11/2026)

1. `terraform validate` retornou **Success! The configuration is valid.**
2. `terraform plan` concluiu gerando plano com ação `+ create`, incluindo `aws_subnet.privada`.
3. O trecho do plano indicou bloco CIDR **10.20.20.0/24** para a subnet e zona de disponibilidade **us-east-2a**.
4. O plano também consultou `data.aws_caller_identity.atual`, que obteve retorno da AWS.

**Distinção essencial:** `terraform plan` é uma simulação das alterações, não a criação de recursos. **Não há evidência suficiente de `terraform apply` bem-sucedido nem de uma subnet efetivamente provisionada.**

### Ponto de atenção: região

A região padrão do perfil CLI registrada era **us-east-1**, mas o plano mostrou a zona **us-east-2a**, que pertence à região **us-east-2**. É possível que o provider Terraform defina explicitamente outra região; por isso deve-se conferir `provider "aws"` e a região efetiva **antes de executar qualquer `apply`**.

## Comandos documentados

```bash
cd ~/projetos/aws-home-lab
terraform fmt -check
terraform validate
terraform plan
```

- `cd`: altera o diretório de trabalho para a pasta que contém a configuração do Terraform.
- `terraform fmt -check`: verifica a formatação padrão dos arquivos Terraform sem alterá-los.
- `terraform validate`: analisa a consistência sintática/estrutural da configuração local e dos provedores já inicializados; não garante que a infraestrutura seja gratuita ou funcional.
- `terraform plan`: compara o estado conhecido e o código e apresenta quais recursos seriam criados, modificados ou removidos. Pode consultar APIs remotas; não aplica a mudança proposta.

### Correspondências AWS ↔ infraestrutura tradicional

| AWS | Conceito aproximado on-premises |
| --- | --- |
| AWS CLI | Ferramenta de administração remota/script para gerenciar recursos |
| IAM role / STS | Identidade, permissões e sessão autenticada de administração |
| VPC | Rede lógica isolada com políticas de roteamento e segurança |
| Subnet | Sub-rede IP / VLAN e segmento lógico |
| Availability Zone | Domínio físico de falha/instalação dentro da região |
| Terraform | Automação declarativa para configuração e provisionamento |

## Controle de custos e segurança

O projeto busca permanecer dentro das condições do AWS Free Plan, mas **uma simulação aprovada não garante custo zero**. Antes de provisionar, revisar limites do plano, região, custos das dependências e alertas de cobrança.

Não incluir em arquivos públicos: identificadores completos de conta/STS, tokens, chaves de acesso, `.tfstate`, `.tfstate.backup`, diretórios `.terraform` com conteúdo sensível ou `.tfvars` com segredos.

## Próximas etapas

- [x] AWS CLI instalado e sessão AWS validada.
- [x] Terraform instalado e `terraform validate` concluído com sucesso.
- [x] `terraform plan` executado e subnet privada planejada.
- [ ] Conferir discrepância entre `us-east-1` e `us-east-2a`.
- [ ] Revisar a VPC, associações, rotas, regras e custos de toda a infraestrutura prevista.
- [ ] Confirmar a criação real de recursos com evidências de `apply` e consultas na AWS (se autorizado e compatível com os limites financeiros).
- [ ] Validar conectividade entre a AWS e o laboratório Proxmox; esta etapa ainda **não foi concluída**.
