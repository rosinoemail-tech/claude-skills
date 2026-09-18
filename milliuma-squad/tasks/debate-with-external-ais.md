---
name: debate-with-external-ais
owner: idealizer | strategist
inputs: [content_to_validate, debate_focus]
outputs: [synthesized_insights]
backends: [consult-gpt, consult-gemini]
---

# Task: Debate Multi-IA

## Objetivo
Validar um brief, diagnóstico ou hipótese cruzando 3 perspectivas: Claude (interna), ChatGPT (devil's advocate), Gemini (analista estruturado).

## Procedimento

### Passo 1 — Monte o Pacote de Debate
```
CONTEXTO: {1-2 parágrafos descrevendo o projeto}
CONTEÚDO: {brief, diagnóstico ou hipótese a debater}
FOCO DO DEBATE: {o que você quer estressar}
```

### Passo 2 — Dispare Consulta ao ChatGPT
Use [[consult-gpt]] com prompt no formato de devil's advocate:
- Furos lógicos
- Assumptions perigosas
- Riscos invisíveis

### Passo 3 — Dispare Consulta ao Gemini
Use [[consult-gemini]] com prompt no formato analista estruturado:
- Viabilidade técnica
- Viabilidade de mercado
- Dependências críticas
- Perguntas críticas

### Passo 4 — Síntese
Você (Claude) é o **curador**. Produza um documento interno:

```markdown
## Convergência (todos concordam)
- {ponto 1}
- {ponto 2}

## Divergência Crítica
- Claude diz: {X}
- ChatGPT diz: {Y}
- Gemini diz: {Z}
→ Para o usuário decidir: {pergunta}

## Riscos Ranqueados (alto → baixo)
1. {risco crítico} — fonte: {GPT|Gemini|ambos}
2. ...

## Perguntas Críticas Não Respondidas
1. {pergunta}
2. ...
```

### Passo 5 — Apresentação ao Usuário
**Nunca** cole as respostas brutas. Mostre apenas:

- Top 3 divergências relevantes
- Top 3 riscos
- Top 3 perguntas críticas

E pergunte: *"O que você quer endereçar primeiro?"*

## Critério de Sucesso

- ✅ Ambas as IAs externas consultadas
- ✅ Síntese gerada (não cópia)
- ✅ Apresentação ao usuário focada em decisão, não em informação
