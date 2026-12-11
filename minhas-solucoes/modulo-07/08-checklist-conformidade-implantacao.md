# M07 › 8.2 Governança e compliance + M08 › 5.1 portão de entrada — aplicados à implantação da Ágape

Data: 2026-12-11. Sistema: HealthMES. Aplicação no sistema (documento, não código): `docs/implantacoes/agape-fono/orientacao-sessao.md` na branch `implantacao/agape-fono` do repositório `healthmes`.

## Conceito
- **Checklist de conformidade por evento** (`compliance-checklist-prompt.md`): para cada evento (deploy, mudança de escopo, decisão de arquitetura) gerar no máximo 5 bloqueadores, 5 verificações operacionais e 4 informativos, cada um com critério objetivo de "passou". Com dado sensível, é obrigatório um bloqueador de consentimento e um informativo de registro de tratamento.
- **Portão de entrada para novo consumidor** (`enterprise-stack-canvas.md`, seção 4): quem aprova, o que é revisado e o que acontece se a revisão for pulada, antes de um tenant novo herdar a infraestrutura compartilhada. Junto, o mapa compartilhado × específico e os 3 princípios.

## Como foi aplicado
- Evento escolhido: **primeiro paciente real de uma clínica nova** (Ágape, fonoaudiologia). Bloqueadores: contrato LGPD, portão automático de isolamento com contas QA de fono, cadastro no Console com profissão/CBO certos, canal de WhatsApp próprio, aprovações das fases.
- Portão: Nelson aprova plataforma e dados; a responsável técnica da clínica aprova o fluxo clínico de fono. Pular = fono herdando regras de médica homeopata ou, no pior caso, vazamento entre clínicas.
- Mapa compartilhado × específico por tenant (clínica) e avaliação dos 3 princípios: o mais frágil é Loose Coupling (telas e textos ainda presumem médica/homeopatia).
- O mesmo documento orienta toda sessão nova da implantação (regras + prompt de abertura).

## Lição
O checklist só funciona porque cada item tem critério verificável no sistema (ex.: `fora_qa = 0` no teste de isolamento), não "verificar se está seguro". Vale como modelo para toda clínica nova e para a nova planta do MES.
