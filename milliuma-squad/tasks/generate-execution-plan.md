---
name: generate-execution-plan
owner: strategist
inputs: [validated_diagnosis, debate_synthesis]
outputs: [phase_plan_document]
---

# Task: Gerar Plano de Execução

## Objetivo
Produzir documento estruturado com fases, dependências e squads ativadas para projeto existente.

## Template Obrigatório

```markdown
# Plano Tático — {Nome do Projeto}

**Data:** {YYYY-MM-DD}
**Origem:** milliuma-squad / strategist
**Status:** ✅ Aprovado pelo usuário

---

## Diagnóstico
{5 bullets descrevendo estado atual real}

## Dor Central
{a dor real — se diferente da declarada, explique}

---

## Fases Propostas

### Fase 1 — {Nome}
- **Objetivo:** {o que entrega}
- **Squads ativadas:** {lista priorizada}
- **Dependências:** {nenhuma | lista}
- **Critério de saída:** {como saber que terminou — mensurável}
- **Estimativa:** {tempo/esforço}
- **Riscos da fase:** {top 2}

### Fase 2 — {Nome}
{mesma estrutura}

### Fase N
{...}

---

## Mapa de Dependências
{tabela ou grafo textual mostrando o que depende do quê}

## Próximo Passo Imediato
{a primeira ação concreta antes de qualquer squad ser acionada}

---

## Riscos Globais
| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| ... | A/M/B | A/M/B | ... |

---

## Aprovação
- [✓] Usuário aprovou em {data}
- [✓] Diagnóstico validado com debate multi-IA
- [✓] Plano revisado pelo strategist
```

## Critério de Sucesso

- ✅ Cada fase tem critério de saída concreto
- ✅ Mapa de dependências explícito
- ✅ Próximo passo imediato é uma ação, não um conceito
- ✅ Aprovação registrada
