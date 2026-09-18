---
name: review
owner: genesis-chief
inputs: [output_from_specialist_agent]
outputs: [review_result]
---

# Task: Review Interno

## Objetivo
Revisar a saída do `idealizer` ou `strategist` antes do handoff ao Orchestrador.

## Checklist de Review

Aplique [[output-quality]] como referência.

### Para Briefs (do idealizer)
- [ ] 10 seções todas preenchidas
- [ ] Sem placeholders ou textos genéricos
- [ ] Métricas de sucesso são mensuráveis
- [ ] Squads recomendadas com justificativa
- [ ] Aprovação do usuário registrada

### Para Planos (do strategist)
- [ ] Diagnóstico baseado em evidências (não em opinião)
- [ ] Cada fase tem critério de saída concreto
- [ ] Mapa de dependências explícito
- [ ] Próximo passo imediato é uma ação
- [ ] Aprovação do usuário registrada

## Resultado

```yaml
review:
  status: approved | needs_revision
  blocking_issues: [lista se status=needs_revision]
  reviewer: genesis-chief
  timestamp: {ISO8601}
```

## Critério de Sucesso

- ✅ Todos os itens do checklist verificados
- ✅ Issues bloqueantes nomeadas se houver
- ✅ Status registrado
