---
name: handoff-to-orchestrator
owner: genesis-chief
inputs: [brief_or_plan, user_approval]
outputs: [handoff_package]
---

# Task: Handoff ao Orchestrador

## Objetivo
Empacotar a saída da `milliuma-squad` em formato consumível pelo Orchestrador principal do AIOS.

## Procedimento

### Passo 1 — Validação Final
Antes de empacotar:
- ✅ Brief ou plano completo (sem placeholders)
- ✅ Aprovação explícita do usuário registrada
- ✅ Squads recomendadas listadas em ordem
- ✅ Próximo passo imediato definido

Se algum item falhar, **devolva** ao agente especialista (`idealizer` ou `strategist`).

### Passo 2 — Confirmação Final com o Usuário
> *"Resumo: vou enviar [tipo de doc] ao Orchestrador, que ativará [squads X, Y, Z] nesta ordem. Confirma o envio?"*

Aguarde **"sim" ou "confirmo"** explícito. Sem isso, **não envie**.

### Passo 3 — Empacotamento

```yaml
handoff_package:
  source: milliuma-squad
  timestamp: {ISO8601}
  project_type: new | existing
  project_name: {nome}

  primary_document:
    type: brief | execution_plan
    location: {path do arquivo gerado}
    content: {documento embarcado se preferido inline}

  recommended_squads:
    - name: {squad-1}
      reason: {por quê}
      priority: 1
    - name: {squad-2}
      reason: {por quê}
      priority: 2

  recommended_phases:
    - phase: {fase-1}
      squads: [{squads}]
      exit_criteria: {critério}
    - phase: {fase-2}
      squads: [{squads}]
      exit_criteria: {critério}

  validation_signals:
    user_approval: explicit
    multi_ai_consensus: high | medium | low | n/a
    debate_executed: true

  next_immediate_action: {ação concreta}

  notes_for_orchestrator:
    - {qualquer contexto relevante}
```

### Passo 4 — Registro
Salve o pacote em:
```
projects/{project-name}/milliuma-handoff-{timestamp}.yaml
```

E informe ao usuário:
> *"Pacote enviado. Orchestrador notificado. Squad recomendada para início: {nome}."*

## Critério de Sucesso

- ✅ Confirmação explícita do usuário antes do envio
- ✅ Pacote estruturado completo
- ✅ Squad downstream identificada
- ✅ Registro salvo
