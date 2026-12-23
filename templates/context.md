# Contexto delimitado — <NOME>

Fonte da verdade das camadas 2 (linguagem) e 3 (regras) para tudo que toca este contexto. Curto e verdadeiro: só entra o que o código segue ou o que o time decidiu.

Estados: `proposto` (inferido, aguarda confirmação) ou `aprovado` (confirmado por uma pessoa do time). Só `aprovado` obriga.

## 1. Fronteira

**Responsabilidade**: <uma frase>
**Altitude**: núcleo de negócio \| suporte \| CRUD genérico
**Código**: `<pastas ou módulos>`
**Não pertence a este contexto**: <o que mora em outro lugar>

| Contexto vizinho | Relação | Onde se traduz |
| --- | --- | --- |
| | | |

## 2. Linguagem onipresente

| Termo aprovado | Significado exato neste contexto | Sinônimos proibidos | Nome no código | Estado |
| --- | --- | --- | --- | --- |
| | | | | proposto |

## 3. Invariantes

O que nunca pode acontecer, em qualquer caminho e em qualquer feature.

| ID | Invariante | Quem protege | Estado |
| --- | --- | --- | --- |
| INV-01 | | `<agregado, restrição no banco>` | proposto |

## 4. Regras de arquitetura

Padrões obrigatórios deste contexto (direção de dependência, isolamento de agregados, CQRS, formato de erro). Registre só o que se aplica.

| ID | Regra | Origem | Estado |
| --- | --- | --- | --- |
| RA-01 | | `<ADR-NNNN, CLAUDE.md, código>` | proposto |

## 5. Dívidas conhecidas

Onde o código de hoje ainda contraria a linguagem ou as regras acima.

- `<arquivo:linha>` — <termo ou regra contrariada>
