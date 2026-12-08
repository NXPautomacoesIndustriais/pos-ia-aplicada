# [Módulo 04] Aula 09 — Multi-Agent Systems (OpsPilot) aplicado ao time de implantação

Código da aula (não editar): `modulo04-criacao-de-agentes-autonomos-novo/09-multi-agent-systems/`, pasta `src/team/`.
Spec da aula: `specs/018-team-mode/spec.md`.

## 1. O conceito em um minuto

Até a aula 08, o OpsPilot era **um agente só** que escolhia uma estratégia (react, plan-execute, reflect). Na aula 09 ele vira uma **equipe**:

- Um **supervisor** que não faz o trabalho. A cada rodada ele lê o pedido e o que já foi produzido e responde só uma estrutura `{ next, brief }`: quem trabalha agora e com qual instrução.
- Um **blackboard** (quadro compartilhado) no estado do grafo. Cada papel escreve nele a sua contribuição, e o supervisor decide sempre olhando para ele.
- **Papéis especializados**, cada um com ferramentas diferentes:
  - **analista**: só ferramentas de leitura (alertas, incidentes, runbooks, status de provedor). Produz fatos e não propõe solução.
  - **planejador**: nenhuma ferramenta. Transforma os fatos em plano numerado.
  - **executor**: só ferramentas de incidente (abrir, resolver, listar), sem contornar a aprovação humana da aula 07.
- **Controle por código, não por prompt**: o papel não recebe a ferramenta que não pode usar (FR-007). Não é "por favor não altere", é "você não tem como alterar".
- **Teto de 8 handoffs** por turno. Atingido o teto, o supervisor encerra à força e responde com o resumo do blackboard, sem erro para o usuário.
- **Degradação controlada**: decisão malformada do supervisor vira encerramento com o que já existe; falha de um papel vira uma entrada `error` no blackboard e o controle volta para o supervisor.
- **Trace de handoff**: cada decisão do supervisor vira um evento `{type: "handoff", node: "supervisor", to, content: brief}`, visível no "ver raciocínio" do War Room.

O fluxo típico é `supervisor → analista → supervisor → planejador → supervisor → executor → supervisor → done`. O controle sempre volta ao supervisor entre os papéis.

## 2. Onde está cada peça no código

| Peça | Arquivo | O que olhar |
|---|---|---|
| Decisão estruturada | `src/team/supervisor.ts` | `supervisorDecisionSchema` (zod) com `next` em enum + `brief`; `withStructuredOutput` |
| Tabela de papéis do supervisor | `src/team/supervisor-prompt.ts` | quando escolher cada papel, sequência típica, "teto de 8" |
| Blackboard | `src/team/blackboard.ts` | `BlackboardEntry {role, kind: facts/plan/execution/error, brief, content}` |
| Papéis | `src/team/roles.ts` | prompts de personalidade; analista e executor são `createReactAgent` com lista de tools fechada; planejador é uma chamada pura ao modelo |
| Grafo | `src/team/team-graph.ts` | `StateGraph` supervisor ⇄ papéis, reducer que concatena o blackboard, `MAX_HANDOFFS = 8`, prefixos de encerramento |
| Integração | `src/team/team-strategy.ts` + `src/graph/router-prompt.ts` | rota `team` no roteador da aula 06 |

O que a própria aula avisa que ficou de fora: o exercício de **consenso** (dois pareceres independentes + juiz estruturado) não foi implementado.

## 3. Como rodar (WSL do Nelson)

Rodar a partir de uma cópia ou direto na pasta da aula (só gera `node_modules`, que está no `.gitignore`). Funciona com o Node 22; o projeto declara `@types/node` 22.

```bash
cd modulo04-criacao-de-agentes-autonomos-novo/09-multi-agent-systems
npm ci && cp .env.example .env      # colocar a chave do modelo no .env para o modo real
node --import tsx --test src/team/*.test.ts   # só os testes do modo equipe (sem rede, com fakes)
npm test && npm run typecheck                  # suíte completa
npm run dev                                    # API; POST /chat com pedido que exija análise + plano + ação
```

Resultado conferido em 2026-12-08 (Node 22, ambiente de nuvem, sem chave de modelo):
- Testes do modo equipe: **17 de 17 passaram**.
- Suíte completa: **214 de 216 passaram**. As 2 falhas são de memória semântica (`embeddings.test.ts` e `memory-store.test.ts`) porque o ambiente não baixou o modelo `Xenova/all-MiniLM-L6-v2`; nada a ver com a aula 09. No WSL, com internet, devem passar.
- `typecheck`: ok.

Os testes que mais ensinam, em `src/team/team-graph.test.ts`: "supervisor cycle delegates in order", "never-finishing supervisor stops after exactly 8 delegations" e "role failure appends error entry".

## 4. Onde se aplica: o time de implantação

### Como é hoje

As skills `implantacao-orquestrador` e `implantacao-descoberta` já desenham uma equipe: fases 1 a 7, um "agente" por fase, portões de aprovação do Nelson e uma fonte única em `docs/implantacoes/<slug>/` com `00-status.md`. Mas tudo isso é **instrução de prompt** para um único agente:

- Quem decide a próxima fase é o mesmo modelo que executa a fase, lendo o texto da skill.
- Nada impede estruturalmente que a "descoberta" altere código ou que a fase de cadastro rode fora da homologação. A proteção é o texto "nunca faça".
- O portão do Nelson depende de o modelo lembrar de parar.
- Não há registro padronizado de quem passou o trabalho para quem e com que instrução.

### Mapeamento OpsPilot → implantação

| OpsPilot (aula 09) | Time de implantação |
|---|---|
| Supervisor `{next, brief}` | `implantacao-orquestrador` vira supervisor: só decide a próxima fase e escreve o brief; não executa fase |
| `next` em enum validado | `descoberta`, `planejamento`, `preparacao`, `cadastro`, `treinamento`, `validacao`, `aguardar_nelson`, `done` |
| Blackboard | Os arquivos de `docs/implantacoes/<slug>/`: `01-escopo` e `02-lacunas` = fatos; `03-cronograma-riscos` = plano; `04`–`06` = execução |
| Analista (só leitura) | `implantacao-descoberta`: lê `CLAUDE.md`, `docs/modulos/`, consulta o banco com papel **somente leitura**; entrega matriz processo × sistema e lacunas. Não propõe cronograma, não altera nada |
| Planejador (sem ferramentas) | Fase 2, cronograma e riscos: só lê o blackboard e escreve plano. Se faltar fato, diz qual |
| Executor (sob aprovação humana) | Fases 3 e 4: threads de desenvolvimento e cadastro **só em homologação**; credencial de produção simplesmente não existe para esse papel |
| Aprovação humana da aula 07 | Portão do Nelson: o supervisor tem a opção `aguardar_nelson`, e o código para ali; não é o modelo que "lembra" de parar |
| Evento `handoff` no trace | Seção "Decisões e handoffs" no `00-status.md`: data, de → para, brief |
| Teto de 8 handoffs | Limite de rodadas por sessão; ao bater, para e resume o status ao Nelson |
| Papel falhou → `error` no blackboard | Fase que não conseguiu concluir registra o motivo no `00-status.md` e volta ao supervisor, sem seguir em frente |
| Consenso (exercício não feito) | Dois pareceres independentes de priorização MoSCoW e de estimativa de horas, mais um juiz, antes de ir para a proposta comercial |

### Ganhos específicos por sistema

- **HealthMES (LGPD)**: o papel de descoberta recebe ferramentas que leem estrutura e configuração, nunca tabelas de pacientes. A regra "nenhum dado identificável na conversa" deixa de depender do prompt.
- **MES (multi-planta)**: o executor de cadastro recebe ferramenta parametrizada com a `planta_id` da planta nova em homologação; não há como cadastrar em outra planta.
- **Os dois**: o `00-status.md` vira um log auditável de decisões, útil quando o Nelson está tocando várias implantações em paralelo e volta depois de dias.

### Esboço da decisão do supervisor (ilustrativo, não aplicado)

```ts
const decisaoImplantacao = z.object({
  next: z.enum([
    "descoberta", "planejamento", "preparacao", "cadastro",
    "treinamento", "validacao", "aguardar_nelson", "done",
  ]),
  brief: z.string(),           // instrução da fase ou pergunta ao Nelson
  arquivoAlvo: z.string(),     // ex.: docs/implantacoes/clinica-fono/02-lacunas.md
});
```

## 5. Caminhos para virar orquestrador de verdade

Do mais simples ao mais robusto. A recomendação é começar pelo primeiro.

1. **Subagentes do Claude Code com ferramentas restritas**: cada fase vira um agente em `.claude/agents/<fase>.md` no repositório do sistema, com a lista de `tools` fechada (descoberta sem `Edit`/`Write` em código, por exemplo). A skill do orquestrador passa a delegar a esses agentes e registrar os handoffs no `00-status.md`. Aproveita o que já existe e não exige infraestrutura nova.
2. **Agente n8n**: supervisor e papéis como agente n8n, com o portão do Nelson como aprovação por WhatsApp. Bom quando a implantação também envolve mensagens ao cliente.
3. **LangGraph como no OpsPilot**: grafo próprio com teto, trace e testes com fakes. É o mais controlado, mas é um serviço novo para manter, e o Nelson é desenvolvedor único.

## 6. Status

Aplicação registrada como **sugerida** em [`../aplicacoes.md`](../aplicacoes.md). Nada foi alterado nas skills nem nos sistemas. Se aprovada, a execução é pela thread do Projeto do sistema, registrando no roadmap.
