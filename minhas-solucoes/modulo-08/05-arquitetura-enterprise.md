# [Módulo 08] Aula 5.1 — Stack enterprise aplicado ao menu admin do HealthMES

Material da aula (não editar): `modulo08-arquitetura-de-sistemas-com-ia/modulo-05-arquitetura-enterprise/enterprise-stack-canvas.md`.
Apoio: `modulo07-ferramentas-de-ia-para-gestao-de-projetos/modulo-08-governanca-e-compliance/compliance-checklist-prompt.md` (M07 8.2).

## 1. O conceito em um minuto

A aula pega a arquitetura de um sistema (Gateway → Orquestrador → Modelo+RAG → Approval Gate) e pergunta o que muda quando ela passa a atender **vários times/estudos/tenants ao mesmo tempo**. Três ideias valem para qualquer SaaS, não só para IA:

- **Mapa compartilhado × específico**: decidir explicitamente o que existe uma vez só na plataforma (autenticação, serviço de IA, observabilidade) e o que é de cada tenant (prompt de domínio, cache, base de cláusulas).
- **Três princípios**: Loose Coupling, Clear Interfaces e **Policy-Driven Control** — limites de acesso e custo numa política central avaliada em runtime, não espalhados no código de cada consumidor.
- **Portão de entrada para novo consumidor**: quem aprova, o que é revisado e o que acontece se a revisão for pulada.

## 2. Exercício: canvas preenchido para o HealthMES

O protótipo de model tiering da aula roda com Ollama local; não foi executado aqui. O exercício feito foi preencher o canvas com o ecossistema HealthMES.

### Mapa compartilhado × específico

| O que é | Plataforma (uma vez só) | Por clínica (B2B) | Por produto/criador (B2C) |
|---|---|---|---|
| Autenticação e contas | ✅ | | |
| Catálogo de papéis e permissões | ✅ | papéis aplicados por clínica | papéis aplicados por produto |
| Motores de IA, custos, observabilidade | ✅ (consumo medido por clínica e produto) | | |
| Equipe, agenda, convênios, financeiro | | ✅ | |
| Dado clínico de paciente | | ✅ (só profissionais da clínica) | |
| Conteúdo, planos e preços do produto | | | ✅ |
| Auditoria | ✅ trilha única | visão filtrada da clínica | visão filtrada do produto |

### Checklist dos 3 princípios (hoje)

- [ ] **Loose Coupling**: Operação de uma clínica (confirmações, calendário, quotas) mora no painel da plataforma; não dá para entrar a 2ª clínica sem misturar.
- [ ] **Clear Interfaces**: Não há contrato de "console": `/admin`, `/clinic/*` e `/settings/*` se sobrepõem.
- [ ] **Policy-Driven Control**: `has_role admin` global em 258 políticas RLS; permissão decidida tela a tela. Ponto mais frágil.

### Portão de entrada (tela ou módulo novo no admin)

- Quem aprova: Nelson.
- O que é revisado: console e escopo (plataforma · clínica · produto), permissão exigida, grupo do menu, se outra tela já faz isso.
- Se pular: o menu volta a ser uma lista de telas sem dono, e uma clínica pode enxergar dado de outra.

## 3. Onde aplicar

HealthMES, módulo Admin (`docs/modulos/admin.md`): separar Console da Plataforma (`/admin`), Gestão da Clínica (`/clinic/gestao`) e Estúdio de Produtos (B2C); modelo de permissões com escopo; registro de navegação com teste que impede rota sem dono/permissão.

Proposta completa (Claude Doc): https://claude.ai/artifact/4nqkk67ocCrp6NTDL1CunX

Status no catálogo: **sugerida**. Aplicar é pela thread do Projeto do HealthMES, com aprovação do Nelson.
