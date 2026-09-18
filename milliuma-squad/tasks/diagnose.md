---
name: diagnose
owner: genesis-chief | strategist
inputs: [project_or_situation]
outputs: [diagnosis_report]
---

# Task: Diagnóstico (genérico)

## Objetivo
Avaliação rápida da saúde de um projeto, ideia ou processo em andamento.

## Procedimento

1. Liste **3 pontos fortes** observados
2. Liste **3 pontos fracos** observados
3. Liste **3 riscos** prioritários
4. Liste **3 perguntas críticas** que precisam de resposta
5. Recomende **1 próxima ação** concreta

## Output

```markdown
# Diagnóstico: {alvo}

## Pontos Fortes
- {1}
- {2}
- {3}

## Pontos Fracos
- {1}
- {2}
- {3}

## Riscos Prioritários
1. {alto impacto}
2. {médio}
3. {baixo mas relevante}

## Perguntas Críticas
- {1}
- {2}
- {3}

## Próxima Ação Recomendada
{ação concreta, mensurável}
```

## Critério de Sucesso

- ✅ Output em formato padrão
- ✅ Cada item é específico, não genérico
