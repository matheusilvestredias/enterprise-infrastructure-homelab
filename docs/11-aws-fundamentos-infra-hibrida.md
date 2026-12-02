# 11 — AWS: preparação para infraestrutura híbrida

**Atualização:** 02/12/2026  
**Status:** conta e ferramentas preparadas; VPC, subnets, route tables e associações NACL **criadas/consultadas posteriormente**. **A conexão operacional Proxmox–AWS continua pendente.** Veja [etapa 13](13-aws-vpc-subnets-rotas-acls.md).

## Objetivo

Expandir o laboratório local Proxmox/Ubuntu para estudos de Cloud Computing, IAM, automação e Terraform, com atenção especial ao controle de custos.

## Ambiente local registrado

- Host local virtualizado com Proxmox VE.
- VM `ubuntu-server-01` utilizando Ubuntu Server **24.04.5 LTS** (KVM/QEMU), conforme diagnóstico de 29/11.
- Kernel ativo observado: `6.8.0-149-generic`; pacote de kernel `6.8.0-151-generic` identificado como atualização pendente, sem confirmação de reinicialização.
- AWS CLI **2.42.5** instalada.
- Terraform **1.17.2** instalado.
- `curl` e `unzip` disponíveis no ambiente.
- `sudo apt update` executado; existiam 32 pacotes atualizáveis no diagnóstico.

## Acesso AWS validado

- Região configurada no perfil local `lab-aws`: `us-east-1`.
- `aws sts get-caller-identity --profile lab-aws` retornou identidade STS de uma sessão assumindo a role `AccountFullAccessRole`.
- Essa resposta comprova que o perfil conseguiu se autenticar e consultar a identidade AWS naquele momento. **Não prova implantação de instâncias, redes, armazenamento ou integração VPN.**
- Identificadores de conta e sessão STS foram omitidos da documentação pública.

## Controle de custos

- Conta AWS Free Plan em uso.
- Créditos informados: **US$100**; custo registrado em novembro: **US$0** na consulta relatada.
- Janela de uso informada: **167 dias**, com data prevista de encerramento em **13/05/2027**, sujeita às condições da conta.
- MFA configurado no acesso relevante.
- Orçamento/alerta de custo registrado como `AWS-LAB-ZERO-SPEND`.

**Importante:** o registro de custo zero é uma fotografia do momento consultado, e não garantia de ausência de cobranças futuras. Continuar verificando cobertura do Free Plan, créditos, budgets e cobrança antes de provisionar recursos.

## Comandos de diagnóstico (somente leitura)

```bash
aws --version
terraform version
aws configure get region --profile lab-aws
aws sts get-caller-identity --profile lab-aws
```

- `aws --version`: mostra a versão do AWS CLI instalada.
- `terraform version`: mostra a versão instalada do Terraform.
- `aws configure get region --profile lab-aws`: consulta a região padrão do perfil local informado.
- `aws sts get-caller-identity --profile lab-aws`: verifica a identidade da sessão autenticada no AWS STS. **A saída contém identificadores da conta e da role; não publicar a resposta bruta.**

## Próximas etapas

- [x] Preparar AWS CLI e autenticação no perfil `lab-aws`.
- [x] Verificar a região e resposta AWS STS.
- [x] Instalar Terraform.
- [x] Configurar mecanismo de alerta/orçamento de custos.
- [ ] Fazer inventário seguro dos serviços e permissões AWS disponíveis.
- [x] Provisionar VPC e duas sub-redes em `us-east-2`.
- [x] Criar e associar tabelas de rotas às subnets; confirmar associações de NACL.
- [ ] Auditar regras de Security Groups, NACL e rotas externas.
- [ ] Validar limites, créditos e custo estimado antes de criar recursos.
- [ ] Criar módulos Terraform de exemplo com variáveis sem segredos e revisão prévia.
- [ ] Implementar e testar integração segura entre o laboratório local e a AWS.
- [ ] Registrar métricas, segurança, conectividade e custos reais da solução.

## Política de segurança do repositório

Não subir perfis de autenticação reais, arquivos `~/.aws/credentials`, tokens, IDs de conta ou de sessão STS, arquivos Terraform state reais, senhas ou chaves privadas. Exemplos devem utilizar placeholders sem dados de produção.
