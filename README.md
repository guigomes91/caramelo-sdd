# 🍬 Caramelo SDD

Plugin de **Spec-Driven Development** para [Claude Code](https://claude.com/claude-code): um fluxo de seis passos que vai da descrição de uma feature até a verificação do que foi implementado, apoiado por dez subagentes especialistas em DDD, OWASP Top 10, SOLID/DRY/KISS, revisão de código, estratégia de testes, contrato de API, persistência e diagramas.

A ideia é simples: **a especificação é o artefato que o código tem de cumprir**, e cada passo do fluxo produz um arquivo versionado em `docs/specs/` que o passo seguinte consome. Nada de "o Claude decidiu a regra de negócio no meio da implementação".

---

## Instalação

### 1. Plugin (recomendado)

Recebe atualizações com `claude plugin update`.

```bash
claude plugin install caramelo --marketplace guigomes91/caramelo-sdd --scope project
```

Ou pelo instalador, que roda direto do GitHub, valida o ambiente e explica o próximo passo:

```bash
npx github:guigomes91/caramelo-sdd install --scope project
```

Escopos: `user` (todos os seus projetos), `project` (o repositório, para o time inteiro, via `.claude/settings.json` versionado) ou `local` (só você, só neste repositório).

### 2. Modo vendor, sem plugin

Copia agentes e skills para dentro do repositório, para quem prefere versionar os arquivos junto com o código:

```bash
npx github:guigomes91/caramelo-sdd vendor
```

Isso escreve `.claude/agents/*.md`, `.claude/skills/caramelo-*/SKILL.md` e `.claude/caramelo/templates/`. Neste modo os comandos ficam com hífen (`/caramelo-spec`), não há atualização automática, e `--force` sobrescreve para atualizar.

Em qualquer modo, `npx github:guigomes91/caramelo-sdd doctor` mostra o que está instalado.

> O pacote não é publicado no npm. Use sempre o prefixo `github:` nos comandos `npx`: sem ele, o npm procura `caramelo-sdd` no registro público, onde esse nome não pertence a este projeto.

---

## A pilha de contexto

O modelo é stateless: a janela de contexto de cada requisição é a única fonte da verdade. Por isso o fluxo trata cada conversa como um processo delimitado e monta sempre as mesmas quatro camadas:

| Camada | O que fixa | Onde mora |
| --- | --- | --- |
| 1. Sistema e papel | persona, perspectiva, limites de autoridade, escopo | `agents/*.md` |
| 2. Linguagem onipresente | termos aprovados, sinônimos proibidos, significado exato | `docs/contexts/<contexto>.md` |
| 3. Regras e restrições | invariantes `INV-*`, regras de arquitetura `RA-*`, formato de resposta | `docs/contexts/<contexto>.md`, `CLAUDE.md`, ADRs |
| 4. Tarefa imediata | a solicitação pontual | o passo do fluxo |

A tarefa nunca revoga as camadas acima dela: se exigir violar uma regra aprovada, o agente para e leva o conflito a você. Termos e regras inferidos entram como `proposto` e só obrigam depois que você os aprova.

Projeto que já usava o Caramelo: rode `/caramelo:init` de novo para criar `docs/contexts/`. Ele preserva o que existe.

---

## O fluxo

```
/caramelo:init        uma vez por projeto — estrutura docs/, contextos delimitados e CLAUDE.md com as convenções reais
      ↓
/caramelo:spec        requisitos REQ-xx + critérios de aceite AC-xx.y verificáveis  → spec.md
      ↓
/caramelo:plan        domínio, contrato, migrações, riscos, diagramas, ADRs          → plan.md
      ↓
/caramelo:tasks       tarefas pequenas, cada uma rastreada a um critério             → tasks.md
      ↓
/caramelo:implement   executa uma tarefa, com teste e revisão rápida no fim
      ↓
/caramelo:review      revisão multiagente do diff, consolidada e priorizada
      ↓
/caramelo:verify      veredito por critério, com evidência em código e teste
```

Fora do fluxo: `/caramelo:diagram <pergunta>` gera C4, sequência, ER ou máquina de estados a partir do código.

Cada feature vive em uma pasta:

```
docs/
├── contexts/
│   └── identidade.md    # linguagem onipresente, invariantes e regras
├── specs/
│   └── verificacao-email/
│       ├── spec.md      # o que precisa ser verdade
│       ├── plan.md      # como vamos fazer, e o que descartamos
│       └── tasks.md     # T-01..T-nn com rastreabilidade AC → T
└── adr/
    └── 0001-argon2id-para-senha.md
```

---

## Os subagentes

Invocáveis direto (`@agent-caramelo:security-owasp`) ou acionados pelas skills do fluxo.

| Agente | Função | Modelo |
| --- | --- | --- |
| `spec-writer` | Requisitos atômicos e critérios de aceite no formato EARS, com não-escopo e decisões pendentes explícitas | opus |
| `ddd-architect` | Contextos delimitados, agregados e invariantes, direção das dependências — e o veredito de **quanto** DDD o caso merece | opus |
| `security-owasp` | OWASP Top 10 2021, categoria por categoria, com cenário de exploração e correção mínima | opus |
| `spec-auditor` | Confronta implementação × spec, critério por critério, com evidência | opus |
| `code-reviewer` | Correção: borda, erro engolido, transação, concorrência, fuso, regressão de contrato | sonnet |
| `clean-code` | SOLID, DRY, KISS, YAGNI e padrões **só quando o problema pede** — com freio contra over-engineering | sonnet |
| `test-strategist` | Rastreabilidade critério → teste, lacunas que importam, test smells | sonnet |
| `api-reviewer` | Verbos, status codes, `problem+json`, paginação, idempotência, quebras de compatibilidade | sonnet |
| `persistence-reviewer` | N+1, índices, transações, locks, migrações seguras com a aplicação no ar | sonnet |
| `diagrammer` | Diagramas do mecanismo real lido do código, em Mermaid, legíveis em tema claro e escuro | sonnet |

Para trocar o modelo de um agente, edite o campo `model` no arquivo correspondente em `agents/` (`opus`, `sonnet`, `haiku` ou `inherit`, que herda o modelo da sessão).

---

## Princípios embutidos nos prompts

Os agentes foram escritos para evitar os três fracassos típicos de revisão automatizada:

1. **Achado sem consequência.** Todo achado precisa de um cenário concreto de falha — entrada, estado, resultado errado. Sem isso, não é reportado.
2. **Altitude errada.** CRUD não recebe proposta de agregado com evento de domínio; núcleo de negócio não recebe `if` empilhado. O `ddd-architect` começa justamente classificando o caso.
3. **Confiança cega no subagente.** A skill `/caramelo:review` deduplica, resolve contradições entre especialistas, descarta ruído e **confere por amostragem** os achados graves antes de relatar.

---

## Personalizar

- **Convenções do projeto**: o `CLAUDE.md` que `/caramelo:init` escreve é lido por todos os agentes. É ali que entram idioma, comandos de teste e regras de camada.
- **Templates**: `templates/spec.md`, `plan.md`, `tasks.md`, `adr.md`, `context.md` (contexto delimitado) e `briefing.md` (formato das 4 camadas) — edite à vontade, as skills usam o que estiver lá.
- **Fluxo**: cada passo é um `skills/<nome>/SKILL.md` em Markdown. Não há código escondido.

---

## Desenvolvimento

```bash
claude plugin validate .                        # valida manifesto, marketplace e componentes
node bin/caramelo-sdd.mjs install --from local  # instala a partir desta pasta
/reload-plugins                                 # recarrega em uma sessão aberta
```

Este repositório já aponta para `guigomes91/caramelo-sdd`, então `npx github:guigomes91/caramelo-sdd install` funciona sem `--from`. Em um fork, ajuste `repository` no `package.json` e em `.claude-plugin/plugin.json`.

## Licença

MIT
