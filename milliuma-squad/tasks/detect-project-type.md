---
name: detect-project-type
owner: genesis-chief
inputs: [user_request, conversation_context]
outputs: [project_type, routing_decision]
---

# Task: Detectar Tipo de Projeto

## Objetivo
Classificar a demanda do usuário como **novo** ou **existente** para rotear ao agente correto.

## Procedimento

1. **Análise passiva primeiro:** examine o histórico da conversa em busca de sinais:
   - **Novo:** "tenho uma ideia", "quero criar", "do zero", "vou começar", "pensei em"
   - **Existente:** "já temos", "auditar", "continuar", caminho de arquivo, URL, nome de produto existente

2. **Se ambíguo, faça UMA pergunta direta:**
   > *"Esse projeto é novo (vamos criar do zero) ou existente (já há algo construído)?"*

3. **Registre a decisão:**
```yaml
project_type: new | existing
confidence: high | medium | low
signals_used: [lista de evidências]
routed_to: idealizer | strategist
```

## Critério de Sucesso

- Classificação feita em **no máximo 2 turnos** com o usuário
- Decisão registrada antes do roteamento
