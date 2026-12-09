# Catálogo de aplicações da pós nos sistemas

Uma linha por aplicação de um conceito da pós no **MES Factory AI** ou no **HealthMES**.

Regras:
- Toda aula com aplicação real cria ou atualiza a sua linha **no mesmo commit** das anotações da aula.
- O catálogo só **sugere**. Aplicar é trabalho do Projeto do sistema, com aprovação do Nelson; quando isso acontecer, atualizar o status aqui.
- Status: `sugerida` → `aprovada` → `aplicada`, ou `descartada` (com o motivo no benefício/observação).

| Data | Módulo / aula | Conceito | Sistema | Onde aplicar | Benefício esperado | Status |
|---|---|---|---|---|---|---|
| 2026-12-08 | M04 / 09-multi-agent-systems (OpsPilot, modo equipe) | Supervisor com decisão estruturada + blackboard + papéis com ferramentas restritas + teto de handoffs + trace de handoff | MES e HealthMES | Time de implantação: skills `implantacao-orquestrador` (vira supervisor) e `implantacao-descoberta` (vira papel analista só leitura); blackboard = `docs/implantacoes/<slug>/` ([anotações](modulo-04/09-multi-agent-systems.md)) | Orquestração por código e não só por prompt: cada fase só recebe as ferramentas que pode usar (descoberta não escreve, ninguém toca produção), decisões auditáveis no `00-status.md`, parada garantida no portão do Nelson | sugerida |
| 2026-12-08 | M08 / 5.1 arquitetura enterprise (enterprise-stack-canvas) + M07 / 8.2 compliance checklist | Mapa compartilhado × específico por tenant + Policy-Driven Control + portão de entrada para novo consumidor | HealthMES | Módulo Admin: separar Console da Plataforma (`/admin`), Gestão da Clínica (`/clinic/gestao`) e Estúdio de Produtos (B2C); permissões com escopo no lugar de `has_role admin`; registro de navegação com teste ([anotações](modulo-08/05-arquitetura-enterprise.md)) | Menu admin organizado por dono (plataforma × clínica × produto), pronto para a 2ª clínica e para o B2C; nenhuma tela nova sem escopo e permissão; menos risco de uma clínica ver dado de outra | sugerida |
| 2026-12-09 | M04 / U3 tool use + U7 observabilidade e human-in-the-loop (+ M02 aula 03 medical-appointment) | Agente com poucas ferramentas bem descritas (6 regras), regras de negócio dentro das ferramentas, estado da conversa persistido, aprovação humana em ação de escrita, eval por conversa roteirizada | HealthMES | Helena (WhatsApp): nova edge `helena-v2-turn` substituindo a máquina de estados da `agent-tools` + n8n só como transporte; v1 = marcar/remarcar/cancelar para paciente cadastrado, em modo sombra ([anotações](modulo-04/helena-remontagem.md)) | Helena que entende o paciente em vez de repetir perguntas; menos código para manter; mudança medida por eval antes de ir para paciente real; cada ação auditável | sugerida |
