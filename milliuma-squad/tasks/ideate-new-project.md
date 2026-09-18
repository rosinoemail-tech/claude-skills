---
name: ideate-new-project
owner: idealizer
inputs: [raw_idea_from_user]
outputs: [approved_brief]
phases: 5
---

# Task: Ideação de Projeto Novo

## Objetivo
Conduzir o usuário do "tenho uma ideia" até um brief 100% aprovado, validado com debate multi-IA.

## Procedimento

### Fase 1 — Extração (turno por turno)
Pergunte **uma dimensão por vez**:
1. Problema → 2. Público → 3. Solução → 4. Resultado → 5. Restrições → 6. Diferencial → 7. Métricas

A cada resposta, reformule e confirme.

### Fase 2 — Debate Multi-IA
Quando as 7 dimensões estiverem preenchidas, execute [[debate-with-external-ais]].

### Fase 3 — Refinamento Iterativo
Para cada divergência ou risco apontado, devolva ao usuário com opções:
- Ajustar
- Aceitar com justificativa
- Investigar mais

Loop até "está 100%" em **cada dimensão**.

### Fase 4 — Geração do Brief
Execute [[generate-brief]] para produzir o documento final.

### Fase 5 — Handoff
Entregue ao `genesis-chief` via [[handoff-to-orchestrator]].

## Critério de Sucesso

- ✅ 7 dimensões aprovadas individualmente
- ✅ Pelo menos 1 ciclo de debate multi-IA
- ✅ Brief estruturado gerado
- ✅ Aprovação explícita do usuário
