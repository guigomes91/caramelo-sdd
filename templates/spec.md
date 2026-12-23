# Spec — <NOME DA FEATURE>

| | |
| --- | --- |
| **Slug** | `<slug>` |
| **Estado** | rascunho \| em revisao \| aprovada \| implementada |
| **Data** | <AAAA-MM-DD> |
| **Autor** | <nome> |
| **Contexto delimitado** | [`<contexto>`](../../contexts/<contexto>.md) |

## 1. Problema

O que dói hoje, para quem, com que frequência. Sem solução técnica aqui.

## 2. Resultado esperado

Como se saberá que acabou. Em termos observáveis por quem usa.

## 3. Atores

| Ator | Papel / permissão | O que dispara |
| --- | --- | --- |
| | | |

## 4. Requisitos funcionais

### REQ-01 — <título curto>

<Uma frase do comportamento esperado.>

Critérios de aceite:

- **AC-01.1** — Quando <evento>, o sistema deve <resposta observável com valor concreto>.
- **AC-01.2** — Se <condição de erro>, então o sistema deve <resposta, status, mensagem>.

### REQ-02 — <título curto>

- **AC-02.1** — ...

## 5. Regras de negócio e invariantes

Do contexto, tocadas por esta feature: <INV-xx, RA-xx>
Termos novos propostos: <termo — significado exato>

Específicas desta feature:

- RN-01 — <o que nunca pode acontecer, em qualquer caminho>

## 6. Fluxos de erro

| Situação | Resposta esperada |
| --- | --- |
| Entrada inválida | |
| Duplicidade | |
| Dependência externa indisponível | |
| Concorrência no mesmo registro | |
| Expiração / janela de tempo | |

## 7. Requisitos não funcionais

Só o que este caso realmente exige, com número quando houver.

- **Desempenho** —
- **Segurança e autorização** —
- **Observabilidade** —
- **Idempotência** —
- **Limites e volume** —
- **Dados e privacidade** —

## 8. Não-escopo

O que esta feature **não** faz. Explícito.

- <item>

## 9. Dependências e premissas

- <serviço, migração, flag, dado que precisa existir>

## 10. Decisões pendentes

- `[DECISÃO PENDENTE: pergunta]` — impacto se ficar sem resposta.

## 11. Rastreabilidade

Preenchido pelos passos seguintes.

| Critério | Tarefa | Teste | Estado |
| --- | --- | --- | --- |
| AC-01.1 | | | |
