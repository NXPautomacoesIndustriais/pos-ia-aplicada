# Catálogo de aplicações da pós nos sistemas

Uma linha por aplicação de um conceito da pós no **MES Factory AI** ou no **HealthMES**.

Regras:
- Toda aula com aplicação real cria ou atualiza a sua linha **no mesmo commit** das anotações da aula.
- O catálogo só **sugere**. Aplicar é trabalho do Projeto do sistema, com aprovação do Nelson; quando isso acontecer, atualizar o status aqui.
- Status: `sugerida` → `aprovada` → `aplicada`, ou `descartada` (com o motivo no benefício/observação).

| Data | Módulo / aula | Conceito | Sistema | Onde aplicar | Benefício esperado | Status |
|---|---|---|---|---|---|---|
| 2026-12-08 | M04 / 09-multi-agent-systems (OpsPilot, modo equipe) | Supervisor com decisão estruturada + blackboard + papéis com ferramentas restritas + teto de handoffs + trace de handoff | MES e HealthMES | Time de implantação: skills `implantacao-orquestrador` (vira supervisor) e `implantacao-descoberta` (vira papel analista só leitura); blackboard = `docs/implantacoes/<slug>/` ([anotações](modulo-04/09-multi-agent-systems.md)) | Orquestração por código e não só por prompt: cada fase só recebe as ferramentas que pode usar (descoberta não escreve, ninguém toca produção), decisões auditáveis no `00-status.md`, parada garantida no portão do Nelson | sugerida |
