---
name: analyze-existing-project
owner: strategist
inputs: [project_location, declared_pain]
outputs: [validated_diagnosis, phase_plan]
phases: 5
---

# Task: Análise de Projeto Existente

## Objetivo
Diagnosticar estado atual de um projeto e produzir plano de fases priorizado.

## Procedimento

### Fase 1 — Mapeamento
Pergunte ao usuário:
- Onde está o projeto (path, repo, URL)
- Estado declarado (produção, beta, MVP)
- Dor atual
- Documentação disponível

### Fase 2 — Leitura Profunda
Examine:
- Estrutura de diretórios
- README e docs
- Configs principais
- Git log (se disponível)
- Briefs/planos anteriores

Sintetize internamente:
```
EXISTE: {...}
INCOMPLETO: {...}
QUEBRADO: {...}
AUSENTE: {...}
```

### Fase 3 — Validação do Diagnóstico
Confirme com o usuário **e** dispare debate via [[debate-with-external-ais]] focado em "estou interpretando isto certo?".

### Fase 4 — Plano de Fases
Execute [[generate-execution-plan]]:
- Diagnóstico
- Dor central (pode diferir da declarada)
- Fases com critério de saída
- Squads ativadas por fase
- Próximo passo imediato

### Fase 5 — Handoff
Entregue ao `genesis-chief` via [[handoff-to-orchestrator]].

## Caso Especial

Se concluir que o projeto precisa ser **repensado do zero**, devolva ao `genesis-chief` com recomendação de redirecionar ao `idealizer`.

## Critério de Sucesso

- ✅ Estado atual mapeado em documento estruturado
- ✅ Diagnóstico validado com usuário + IAs externas
- ✅ Plano de fases com critério de saída concreto
- ✅ Aprovação explícita do usuário
