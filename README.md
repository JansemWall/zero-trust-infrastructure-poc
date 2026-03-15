# Zero Trust Internal Access Gateway PoC

Projeto de referencia para SRE e Platform Engineering com foco em controle de acesso para microsservicos internos.

## Objetivo

Implementar um gateway de acesso que imponha autenticacao forte antes de qualquer requisicao atingir workloads internos.

Princípio operacional: nenhuma requisicao deve transitar para o servico de destino sem validacao de identidade e fator adicional (MFA).

## Topologia

- `Traefik`: edge proxy e roteamento HTTP.
- `Authelia`: policy engine e fluxo de autenticacao/autorizacao.
- `Redis`: sessao/state backend do Authelia.
- `webapp`: workload protegido para validacao do fluxo.

Fluxo de requisicao:

1. Cliente acessa `app.domain.local`.
2. Traefik aplica middleware `forwardAuth`.
3. Authelia avalia sessao e politica.
4. Sem sessao MFA valida, a requisicao e bloqueada/redirecionada para autenticacao.
5. Apenas trafego autenticado segue para o workload.

## Controles de seguranca aplicados

- `default_policy: deny` para fechar acesso por padrao.
- Regra explicita `two_factor` para o dominio da aplicacao.
- Isolamento de segredo via variaveis de ambiente.
- Separacao clara entre plano de acesso (`auth.domain.local`) e plano de aplicacao (`app.domain.local`).

## Segredos e configuracao sensivel

Este repositório nao expõe segredos reais.

- Segredos de runtime sao injetados por variaveis de ambiente no `docker-compose.yml`.
- O arquivo `.env.example` define apenas placeholders (`<REDACTED>`).
- Valores reais devem vir de pipeline segura (Vault, SOPS, Secret Manager, CI protected vars).

Variaveis obrigatorias:

- `AUTHELIA_IDENTITY_VALIDATION_RESET_PASSWORD_JWT_SECRET`
- `AUTHELIA_SESSION_SECRET`
- `AUTHELIA_STORAGE_ENCRYPTION_KEY`
- `BASE_DOMAIN` (padrao de laboratorio: `domain.local`)

## Execucao local

Entradas DNS locais para laboratorio:

```txt
127.0.0.1 app.domain.local
127.0.0.1 auth.domain.local
```

Subida da stack:

```bash
docker compose up -d
```

Endpoints:

- Aplicacao protegida: `http://app.domain.local`
- Portal de autenticacao: `http://auth.domain.local`
- Dashboard Traefik: `http://localhost:8080`

## Evolucao recomendada para producao

- TLS fim a fim com certificados gerenciados.
- Integracao Authelia com IdP corporativo (OIDC/LDAP/AD).
- Politicas por grupo, servico e caminho.
- Observabilidade de autenticacao e autorizacao (logs, metricas, alertas).
- Rotacao automatica de segredos e hardening de imagens.

## Escopo desta PoC

Esta implementacao valida o padrao de **Zero Trust para trafego interno**, demonstrando enforcement de MFA no ponto de entrada e bloqueio por padrao para qualquer requisicao nao autenticada.
