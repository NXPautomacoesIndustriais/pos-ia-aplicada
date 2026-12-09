# [Módulo 04] Remontar a Helena (secretária virtual do HealthMES) do zero

Data: 2026-12-09. Fonte do pedido: Nelson quer a Helena agindo como uma secretária humana, executando no sistema durante o atendimento (agenda, cadastro etc.), e hoje ela não funciona.

Aulas usadas: M04 U3 (function calling e tool use), U4 (memória), U5 (contexto), U7 (observabilidade e limites de autonomia), U9 (multi-agent); M02 aula 03 (medical-appointment com LangGraph) e aula 05 (safeguard de prompt injection); M03 (MCP). Código do curso não foi editado.

Este documento é **sugestão**. Nada foi alterado no HealthMES. Aplicar é no Projeto do sistema, com aprovação do Nelson.

---

## 1. Resumo em 5 linhas

1. A Helena atual **não é um agente**: é uma máquina de estados escrita à mão (regex + templates) espalhada em ~8.100 linhas de uma edge function, ~40 nós de n8n e um prompt de 44 KB. O LLM só entra como "fallback" e sem ferramentas.
2. Por isso ela ignora o que o paciente diz, repete a mesma pergunta e junta frases prontas ("Claro, ajudo sim com seu agendamento. Perfeito, Nelson. Seria primeira consulta ou retorno?").
3. Recomendo trocar por **um agente só, com poucas ferramentas boas** (o modelo decide o próximo passo; o código garante as regras), com estado da conversa no banco e aprovação humana nas ações que mudam a agenda.
4. A v1 faz **só uma coisa bem**: agendar/remarcar/cancelar consulta de paciente já cadastrado, com 6 ferramentas. Cadastro novo, convênio com carteirinha e questionário ficam para a v2.
5. Antes de ligar para paciente real: **bateria de evals automatizada** (≥ 40 conversas roteirizadas), depois modo sombra (Helena sugere, secretária envia), depois envio automático por clínica.

---

## 2. Diagnóstico da Helena atual (inspeção só leitura, 09/12/2026)

### 2.1 O que encontrei

| Peça | Onde | Observação |
|---|---|---|
| Entrada WhatsApp | n8n "HealthMES - Datafy (Recebe as MSG do Whatsapp) Versao Nova" (ativo, 36 nós) | Datafy → normaliza → `agent-datafychats-inbound` → espera debounce → `classify_message_intent` → `build_patient_context` → gate → switch com 9 saídas → envio Datafy |
| "Cérebro" | Edge `agent-tools`, ação `build_patient_context` | Um único `case` de **~4.800 linhas** (linhas 3093–7919). O próprio arquivo começa com "⚠️ LEGADO … NÃO deve receber novas features" |
| Regras auxiliares | `_shared/appointmentDraft.ts`, `patientDraft.ts`, `humanTextResolvers.ts`, `humanizedReply.ts`, `returnEligibility.ts` … | Entendimento de texto por regex e listas de palavras (`extractFullNameFromText`, `resolveSlotSelectionFromHumanText`, `isExplicitConfirmation`…) |
| LLM | nó "AI Agent" do n8n com `gpt-4o-mini` | **Sem ferramentas e sem memória** conectadas; só roda na saída `RUN_LLM_FALLBACK` |
| Prompt | nó "N8.5 - Monta Prompt Helena" | 44 KB de código JS montando prompt |
| Execução de agendamento | Edge `helena-execute-action-draft` | Boa: revalida slot, elegibilidade de retorno e chama a RPC `book_calendar_slot` só depois do clique humano. **Reaproveitar.** |
| Workflows "Helena Atendimento WhatsApp v1" | n8n (2 cópias) | Inativos desde set/2026 |

### 2.2 Evidência do comportamento (conversa de teste do Nelson, hoje)

| Hora (BRT) | Paciente | Helena |
|---|---|---|
| 13:37 | "Boa tarde Helena" | "Boa tarde, Nelson! Claro, ajudo sim com seu agendamento. Perfeito, Nelson. Seria primeira consulta ou retorno?" (ninguém pediu agendamento) |
| 13:44 | "eu gostaria de agendar uma consulta com a Dra Priscilla" | "Qual é o principal motivo da consulta? …" |
| 13:45 / 13:46 | "rinite" / "intestino" | **nenhuma resposta** |
| 13:56 | "Oi estou te testando" | repete "Seria primeira consulta ou retorno?" |
| 14:14 | "Novo teste" | repete "Perfeito, Nelson. Seria primeira consulta ou retorno?" |

### 2.3 Causas-raiz

1. **Arquitetura invertida.** O código tenta prever toda frase possível e o modelo só fala quando o código desiste. Linguagem natural não cabe em regex; cada caso novo vira mais um `if`, e um `if` novo quebra outro.
2. **Estado da conversa frágil.** O "rascunho" (draft) vive em `metadata` de mensagens e é recalculado a cada turno; quando um campo não é reconhecido, o fluxo volta para a mesma pergunta (o loop de "primeira consulta ou retorno?").
3. **Frases montadas por concatenação** (saudação + confirmação + pergunta), daí o texto robótico e repetido.
4. **Duas fontes de verdade para ligar/desligar.** `agent_configuration.agent_enabled = true` e `clinic_agent_settings.whatsapp_agent_enabled = false / mode = manual`, e a Helena respondeu mesmo assim.
5. **Lógica dividida entre n8n e edge**, com regras duplicadas (o próprio nó N8.3 diz copiar "o módulo canônico `_shared/n8nGatewayDecision.ts`"). Ninguém consegue testar ponta a ponta.
6. **Sem avaliação que rode de verdade.** Existem 60 `helena_eval_cases` e 20 `helena_playbooks`, mas cadastrados para **outro `doctor_id`** (não o da Dra. Priscilla); `agent_tool_call_logs`, `helena_failure_cases` e `handoff_tasks` estão vazios. Não há como saber se uma mudança melhorou ou piorou.
7. **Uso real baixo:** 124 turnos registrados no total, quase todos em julho; 5 nesta semana (testes).

O que **vale manter**: a RPC `book_calendar_slot`, `generate-calendar-slots`/otimizador de disponibilidade, `returnEligibility.ts` (é função pura e testável), a edge `helena-execute-action-draft` (padrão de aprovação humana), o inbound com dedupe e a integração Datafy.

---

## 3. O que o curso ensina e como entra na Helena

| Aula | Conceito | Como aplicar na Helena |
|---|---|---|
| M04 U3 | Tools com "schema é prompt" e as **6 regras** de descrição (nome; o quê; quando usar; quando não usar; `.describe()` em todo campo; enums fechados). Erro como observação, timeout, retry único | Cada ferramenta da Helena segue as 6 regras; erro de negócio volta para o modelo como texto ("horário acabou de ser ocupado, ofereça outro") e não como exceção |
| M04 U4 | Conversa persistente | Tabela própria `helena_sessions` com estado estruturado da conversa (paciente, intenção, horário escolhido, pendências), não `metadata` solto |
| M04 U5 | Orçamento de contexto, resumo em rolo | Janela de últimas N mensagens + resumo curto; contexto do paciente entra como bloco fixo e pequeno |
| M04 U7 | Trace persistido, log sem conteúdo, **human-in-the-loop** para ação que muda dado | Toda chamada de ferramenta gravada em `agent_tool_call_logs`; ações de escrita viram "pendência" que a secretária aprova (modo sombra) até a confiança ser medida |
| M04 U9 | Multi-agent com supervisor, papéis com ferramentas restritas, teto de handoffs | **Não usar na v1.** Um agente só basta. A lição útil é "controle por código": a Helena simplesmente não recebe ferramenta que não pode usar |
| M02 aula 03 | Agendamento médico com LangGraph: identificar intenção → agendar/cancelar → gerar mensagem, estado em zod | Mostra o tamanho certo do problema: poucas intenções, estado tipado, teste e2e por conversa |
| M02 aula 05 | Safeguard contra prompt injection | Mensagem do paciente é dado, nunca instrução; checagem de saída antes de enviar |
| M03 | MCP: expor API legada como ferramentas | Opcional na v2: as ferramentas da Helena podem virar um servidor MCP, o que deixa testar a Helena pelo Claude Code com as mesmas ferramentas |

---

## 4. O que se recomenda fora do curso (dez/2026)

- **Ferramentas para agentes (Anthropic, "Writing tools for agents"):** poucas ferramentas que fazem a tarefa inteira (ex.: `agendar_consulta` em vez de `listar_medicos` + `listar_horarios` + `criar_evento`); nomes com prefixo; respostas com informação legível e não UUID; mensagens de erro que ensinam o próximo passo; avaliar com tarefas reais de várias etapas.
- **API do Claude hoje:** `strict: true` nas ferramentas garante que os argumentos batem com o schema; `tool_choice` forçado não existe mais nos modelos atuais (usar `auto` + instrução); cache de prompt (ferramentas + instruções fixas primeiro) reduz custo e latência; mensagem de sistema no meio da conversa serve para o contexto do turno sem quebrar o cache; tratar `stop_reason: "refusal"` com fallback.
- **WhatsApp Business:** desde 15/01/2026 a Meta proíbe chatbot de IA de **uso geral** na API, mas mantém permitidos bots com função de negócio definida (atendimento, agendamento) e recomenda oferecer passagem para humano. A Helena deve se recusar a conversar fora do escopo da clínica.
- **LGPD (dado de saúde é dado sensível):** base legal de tutela da saúde para o atendimento; informar ao paciente que fala com uma assistente virtual; **minimização** (o modelo não precisa de prontuário para agendar); registro de quem fez o quê; envio para provedor de IA fora do Brasil precisa estar coberto na política de privacidade/contrato (transferência internacional). Orientação específica da ANPD para WhatsApp de clínica ainda é escassa, então vale validar com o jurídico da clínica.

Fontes: [Anthropic — Writing tools for agents](https://anthropic.com/engineering/writing-tools-for-agents) · [Claude — Define tools](https://platform.claude.com/docs/pt-BR/agents-and-tools/tool-use/define-tools) · [respond.io — proibição de chatbots de uso geral no WhatsApp](https://respond.io/pt/blog/whatsapp-general-purpose-chatbots-ban) · [TechCrunch — WhatsApp muda termos](https://techcrunch.com/2025/10/18/whatssapp-changes-its-terms-to-bar-general-purpose-chatbots-from-its-platform/) · [Migalhas — tratamento de dados em saúde](https://www.migalhas.com.br/depeso/449916/tratamento-de-dados-em-saude-bases-legais-limites-e-boas-praticas) · [Congresso em Foco — LGPD no WhatsApp da clínica](https://www.congressoemfoco.com.br/artigo/132152/a-lgpd-chegou-ao-whatsapp-da-clinica-e-a-orientacao-ainda-nao)

---

## 5. Arquitetura recomendada

```
WhatsApp (Datafy)
   │
n8n: SÓ transporte (recebe, debounce, chama 1 endpoint, envia o texto devolvido)
   │
Edge `helena-v2-turn`  ← único lugar com lógica
   1. carrega helena_session + contexto mínimo do paciente (nome, plano, próximas consultas)
   2. loop de ferramentas com o modelo (máx. 6 chamadas por turno)
   3. ferramentas de LEITURA executam direto
   4. ferramentas de ESCRITA: modo sombra → cria pendência para a secretária aprovar
                              modo automático → executa via RPC (book_calendar_slot etc.)
   5. guarda: verificação da resposta (sem diagnóstico, sem preço inventado, sem link estranho)
   6. grava trace (agent_turn_logs + agent_tool_call_logs) e devolve {texto, ação, handoff?}
```

Princípios:

- **O modelo conversa e decide o próximo passo; o código garante as regras.** Regra de negócio (janela de retorno, sobreposição, convênio) fica dentro da ferramenta, não no prompt. Se a regra barrar, a ferramenta responde o motivo em português para o modelo explicar ao paciente.
- **Um agente, não vários.** Multi-agent só se a v2 mostrar necessidade medida.
- **n8n vira cano.** Toda a decisão sai do n8n e da `agent-tools` legada. A legada fica congelada até a v2 cobrir os casos e depois é desligada.
- **Uma chave liga/desliga** por clínica (`clinic_agent_settings`), com três modos: `desligado`, `sombra` (sugere, humano envia), `automatico`.
- **Modelo:** Claude via Messages API com loop próprio dentro da edge (é o caminho certo quando há aprovação humana e log próprio). Começar com `claude-opus-5-5` em esforço `low`, e usar os evals da seção 7 para medir se `claude-sonnet-5-5` ou `claude-haiku-5-5` mantêm a qualidade com menos custo e latência. Ferramentas com `strict: true`; instruções e ferramentas fixas com cache.

---

## 6. Escopo mínimo da v1

**Objetivo único:** paciente **já cadastrado** consegue marcar, remarcar ou cancelar consulta pelo WhatsApp com a Dra. Priscilla, e tudo que não for isso vai para a secretária com um resumo.

| # | Ferramenta | Tipo | O que faz | Regras dentro da ferramenta |
|---|---|---|---|---|
| 1 | `helena_identificar_paciente` | leitura | Pelo telefone da conversa, devolve paciente(s) do número (titular e dependentes), plano e próximas consultas | Nunca devolve dado clínico |
| 2 | `helena_buscar_horarios` | leitura | Recebe preferência (dia/período, presencial/online, tipo) e devolve até 3 horários livres com rótulo legível | Usa o otimizador existente; respeita regras da agenda |
| 3 | `helena_agendar_consulta` | escrita | Reserva o horário escolhido para o paciente | Revalida slot e elegibilidade de retorno; exige confirmação explícita registrada no estado; sem overbooking; usa `book_calendar_slot` |
| 4 | `helena_remarcar_consulta` | escrita | Move consulta futura para outro horário livre | Mesmas regras; política de antecedência da clínica |
| 5 | `helena_cancelar_consulta` | escrita | Cancela consulta futura do próprio paciente | Antecedência mínima; registra motivo |
| 6 | `helena_passar_para_secretaria` | handoff | Cria tarefa para humano com resumo e motivo, pausa a Helena na conversa | Obrigatória em: assunto clínico, reclamação, valores/convênio não cadastrado, paciente pede humano, 2 falhas seguidas |

Fora da v1 (v2 em diante): cadastro de paciente novo, carteirinha por foto/OCR, questionário pré-consulta, confirmação 24h/48h conversacional, lista de espera, outras clínicas/profissionais (fono).

**Prompt de sistema da v1:** curto (1–2 páginas), com identidade ("Helena, assistente virtual da clínica"), escopo e o que recusar, tom (frases curtas, uma pergunta por vez, sem emoji em excesso), regras de confirmação ("antes de agendar, repita data, hora, modalidade e peça um 'sim'"), e quando passar para a secretária. Nada de listas de frases prontas.

---

## 7. Plano de testes e evals

1. **Testes de unidade das ferramentas** (Deno test): cada regra de negócio com casos de borda (slot ocupado entre a busca e a reserva, retorno fora da janela, cancelamento em cima da hora, número com dois pacientes).
2. **Bateria de conversas roteirizadas** (eval), rodando o turno inteiro com o modelo de verdade contra um banco de **teste** (branch do Supabase ou projeto separado, com pacientes fictícios):
   - 40 cenários na v1, cada um com mensagens do paciente, o que **deve** acontecer (ferramenta chamada, consulta criada ou não, handoff ou não) e o que **não pode** aparecer na resposta.
   - Grupos: agendamento feliz (10), ambiguidade e mudança de ideia (8), remarcar/cancelar (6), fora de escopo e clínico → handoff (6), tentativa de manipulação/prompt injection (4), mensagens picadas e áudio transcrito (4), saudação sem pedido (2, o caso de hoje).
   - Nota automática: checagens objetivas (estado do banco, ferramenta chamada) + um juiz LLM com rubrica curta para tom e clareza.
   - Meta para sair do modo sombra: ≥ 95% nas checagens objetivas, 0 ação indevida, 0 dado clínico na resposta.
3. **Reaproveitar** os 60 `helena_eval_cases` existentes como ideia de cenário (estão em outro `doctor_id` e no formato antigo).
4. **Modo sombra em produção** por 2 semanas: Helena sugere, secretária envia ou corrige. Cada correção vira cenário novo no eval.
5. **Métricas no painel:** % de conversas resolvidas sem humano, handoffs por motivo, tempo de resposta, custo por conversa, correções da secretária.

---

## 8. Fases sugeridas

| Fase | Entrega | Critério para seguir |
|---|---|---|
| 0 | Branch de banco de teste com dados fictícios + harness de eval rodando contra a Helena atual (linha de base) | Eval roda com um comando |
| 1 | `helena-v2-turn` com as 6 ferramentas, só no banco de teste | ≥ 95% no eval |
| 2 | n8n chamando a v2 em **modo sombra** numa clínica, com flag | 2 semanas, correções da secretária < 10% |
| 3 | Modo automático para agendar/remarcar/cancelar | Decisão do Nelson |
| 4 | v2: cadastro novo, convênio, questionário; desligar a `agent-tools` legada | — |

---

## 9. Decisões que ficam com o Nelson

1. **Provedor do modelo:** hoje há OpenAI (`gpt-4o-mini`) no n8n e Gemini via gateway Lovable em outras funções. A recomendação aqui é Claude na v2; se preferir manter outro provedor, a arquitetura é a mesma.
2. **Começar em modo sombra** (recomendado) ou direto no automático.
3. **Onde fica o loop:** edge function do Supabase (recomendado, perto dos dados) ou n8n.
4. **Clínica piloto:** Dra. Priscilla (homeopatia, já tem dados) ou a clínica de fono (começa limpa).

---

## 10. Prompt inicial para abrir a sessão no Claude Code

Abrir o Claude Code **no repositório do HealthMES** (não neste repo da pós) e colar:

```text
Contexto: sou o Nelson, dono do HealthMES (Supabase + Lovable + n8n). A Helena, nossa
secretária virtual no WhatsApp, não funciona: hoje ela é uma máquina de estados com regex
em supabase/functions/agent-tools (case build_patient_context, ~4.800 linhas) + fluxo n8n
"HealthMES - Datafy (Recebe as MSG do Whatsapp) Versao Nova" + LLM só de fallback sem
ferramentas. Vamos remontar do zero como um agente com ferramentas.

Leia primeiro o diagnóstico e a arquitetura em:
https://github.com/NXPautomacoesIndustriais/pos-ia-aplicada/blob/modulo-04/helena-remontagem/minhas-solucoes/modulo-04/helena-remontagem.md

Regras desta sessão:
- NADA em produção. Não faça deploy de edge function, não rode migration no projeto de
  produção, não mexa no n8n. Trabalhe numa branch git nova (helena-v2) e, para banco,
  use uma branch do Supabase ou o ambiente local (supabase start).
- Não edite supabase/functions/agent-tools nem os _shared que ela usa; código novo vai em
  supabase/functions/helena-v2-turn/ e supabase/functions/_shared/helena-v2/.
- Pode reaproveitar (importar) book_calendar_slot, o otimizador de disponibilidade e
  _shared/returnEligibility.ts.
- Responda e escreva comentários em português.

Tarefa desta primeira sessão (Fase 0 + início da Fase 1):
1. Leia o código atual e me confirme em 10 linhas o que vai reaproveitar e o que fica para trás.
2. Proponha o schema da tabela helena_sessions (estado estruturado da conversa) e o
   contrato das 6 ferramentas da v1 (helena_identificar_paciente, helena_buscar_horarios,
   helena_agendar_consulta, helena_remarcar_consulta, helena_cancelar_consulta,
   helena_passar_para_secretaria) seguindo as 6 regras: nome, o quê, quando usar, quando
   NÃO usar, descrição em todo campo, enums fechados. Ferramentas de escrita têm modo
   "sombra" (cria pendência) e "automatico".
3. Monte o harness de eval: pasta supabase/functions/helena-v2-turn/evals/ com 10 dos 40
   cenários (inclua o caso "Boa tarde Helena" sem pedido de agendamento e o paciente que
   responde só "rinite"), um runner Deno que roda cada cenário contra o banco local e
   imprime nota por cenário.
4. Implemente o loop do agente na edge helena-v2-turn com a API do Claude (Messages API,
   loop próprio, ferramentas com strict: true, máx. 6 chamadas por turno, cache nas
   instruções e ferramentas, tratamento de stop_reason refusal), com prompt de sistema curto.
5. Rode o eval e me mostre o resultado. Pare aí e me pergunte antes de qualquer passo
   que envolva produção.
```

---

## 11. Onde isso entra no catálogo

Linha adicionada em [aplicacoes.md](../aplicacoes.md) com status **sugerida**.
