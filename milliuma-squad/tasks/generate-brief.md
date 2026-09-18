---
name: generate-brief
owner: idealizer
inputs: [approved_dimensions, debate_synthesis]
outputs: [structured_brief_document]
---

# Task: Gerar Brief Final

## Objetivo
Consolidar as 7 dimensões aprovadas + síntese do debate multi-IA em um documento estruturado pronto para handoff.

## Template Obrigatório

```markdown
# Brief — {Nome do Projeto}

**Data de aprovação:** {YYYY-MM-DD}
**Origem:** milliuma-squad / idealizer
**Status:** ✅ Aprovado pelo usuário

---

## 1. Problema
{descrição da dor real, com evidências}

## 2. Público-Alvo
{persona detalhada — quem, onde, quando sente a dor}

## 3. Solução Proposta
{hipótese clara, não vaga}

## 4. Resultado Esperado (12 meses)
{visão concreta com indicadores}

## 5. Restrições
- **Orçamento:** {valor ou faixa}
- **Prazo:** {timeline realista}
- **Recursos:** {time, ferramentas, parceiros}
- **Regulação/Compliance:** {se aplicável}

## 6. Diferencial Competitivo
{por que a sua versão vence a do concorrente}

## 7. Métricas de Sucesso
- **Leading indicators:** {KPIs que você consegue mover}
- **Lagging indicators:** {KPIs que provam o sucesso}

---

## 8. Validação Multi-IA

### Riscos Identificados e Aceitos
| Risco | Fonte | Justificativa de aceite |
|---|---|---|
| {risco} | GPT/Gemini | {por quê o usuário decidiu seguir} |

### Pontos de Divergência Resolvidos
{como cada divergência foi endereçada}

---

## 9. Squads Recomendadas (ordem de ativação)
1. **{squad-1}** — {por quê primeiro}
2. **{squad-2}** — {dependência ou paralelo}
3. ...

## 10. Próximo Passo Imediato
{ação concreta que a primeira squad deve executar}

---

## Aprovação
- [✓] Usuário aprovou em {data}
- [✓] Debate multi-IA executado
- [✓] Brief revisado pelo idealizer
```

## Critério de Sucesso

- ✅ Todas as 10 seções preenchidas
- ✅ Sem placeholders vazios ou genéricos
- ✅ Linguagem clara, evitando jargão
- ✅ Aprovação registrada no documento
