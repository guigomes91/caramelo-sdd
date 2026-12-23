# Pilha de contexto em 4 camadas

O modelo não tem memória própria: só existe o que está na janela de contexto. Um subagente **não vê esta conversa**; o que não estiver no briefing, ou em um arquivo que ele aponte, não existe para ele.

Monte as quatro camadas, nesta ordem, antes de delegar **e** antes de executar um passo você mesmo.

| Camada | O que fixa | De onde vem |
| --- | --- | --- |
| 1. Sistema e papel | persona, perspectiva, limites de autoridade, escopo | o prompt do agente; o briefing só **restringe** |
| 2. Linguagem onipresente | termos aprovados, sinônimos proibidos, significado exato | `docs/contexts/<contexto>.md`, seção Linguagem onipresente |
| 3. Regras e restrições | invariantes `INV-*`, regras de arquitetura `RA-*`, formato de resposta | `docs/contexts/<contexto>.md`, `CLAUDE.md`, ADRs aceitas, `RN-*` da spec |
| 4. Tarefa imediata | uma solicitação pontual, com alvo e critério de pronto | o passo atual do fluxo |

## Regras de uso

1. **Precedência**: a camada 4 nunca revoga a 3, a 2 ou a 1. Se a tarefa exige violar uma regra ou usar um termo proibido, pare e leve o conflito ao usuário. Regra só muda por decisão explícita dele, registrada no arquivo de contexto.
2. **Arquivo é a fonte da verdade**, não a lembrança da conversa. Releia no início de cada passo. Decisão tomada no chat que precise sobreviver ao passo vai para arquivo antes de seguir.
3. **Um contexto delimitado por briefing.** Se a tarefa cruza dois, passe os dois arquivos e diga onde está a fronteira; não funda os glossários.
4. **Só o que restringe esta tarefa.** Cite os `INV-*`, `RA-*` e termos que se aplicam e aponte o caminho do arquivo para o resto.
5. **Só vale o que tem estado `aprovado`.** Termo ou regra `proposto` entra marcado como premissa.
6. **Lacuna é declarada**, nunca preenchida em silêncio: escreva "não há regra registrada sobre X".

## Formato do briefing

```
[CAMADA 1 — PAPEL]
Atue como <agente>. Neste passo você pode <autoridade> e não pode <limite>.

[CAMADA 2 — LINGUAGEM]
Contexto delimitado: <nome> — leia docs/contexts/<contexto>.md
Termos em jogo: <termo> = <significado exato>; nunca <sinônimo proibido>

[CAMADA 3 — REGRAS]
Invariantes: INV-xx <texto>
Arquitetura: RA-xx <texto>; ADR-NNNN
Regras da feature: RN-xx, com o caminho da spec
Formato de resposta: <o do agente, ou a restrição adicional>

[CAMADA 4 — TAREFA]
Solicitação: <uma frase>
Alvo: <arquivos, comando de diff ou critérios AC-*>
Decidido na conversa: <o que o agente não teria como descobrir>
Pronto quando: <condição observável>
```
