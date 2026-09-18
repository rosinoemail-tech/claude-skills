---
name: output-quality
type: checklist
applies_to: [brief, execution_plan, handoff_package]
---

# Checklist: Qualidade de Saída da Milliuma Squad

## Brief (saída do idealizer)

### Completude
- [ ] As 7 dimensões estão preenchidas (Problema, Público, Solução, Resultado, Restrições, Diferencial, Métricas)
- [ ] Validação Multi-IA documentada
- [ ] Squads recomendadas em ordem com justificativa
- [ ] Próximo passo imediato definido
- [ ] Data e status de aprovação registrados

### Qualidade do Conteúdo
- [ ] Problema descrito com **evidência**, não suposição
- [ ] Público-alvo é uma persona específica, não "todo mundo"
- [ ] Solução é uma hipótese clara, não vaga
- [ ] Resultado tem **indicador numérico** ou critério mensurável
- [ ] Restrições são reais (orçamento, prazo, recursos, regulação)
- [ ] Diferencial responde "por que você e não outro?"
- [ ] Métricas distinguem leading vs lagging

### Aprovação
- [ ] Cada dimensão foi aprovada individualmente
- [ ] Pelo menos um ciclo de debate multi-IA foi executado
- [ ] Aprovação final explícita registrada

---

## Plano de Execução (saída do strategist)

### Completude
- [ ] Diagnóstico em 5 bullets sobre estado atual
- [ ] Dor central explicitada (e se difere da declarada)
- [ ] Fases listadas com critério de saída por fase
- [ ] Mapa de dependências entre fases
- [ ] Riscos globais com mitigação
- [ ] Próximo passo imediato definido
- [ ] Aprovação registrada

### Qualidade do Conteúdo
- [ ] Diagnóstico baseado em **evidência** (arquivos lidos, git log, docs)
- [ ] Cada fase tem **critério de saída concreto e mensurável**
- [ ] Squads recomendadas por fase com justificativa
- [ ] Estimativas realistas (não otimistas demais)
- [ ] Dependências entre fases estão explícitas

### Aprovação
- [ ] Diagnóstico validado com usuário
- [ ] Diagnóstico cruzado com GPT e Gemini
- [ ] Aprovação final explícita registrada

---

## Pacote de Handoff (saída do genesis-chief)

### Estrutura
- [ ] Tipo de projeto declarado (new | existing)
- [ ] Documento primário anexado ou linkado
- [ ] Squads recomendadas listadas em ordem de prioridade
- [ ] Fases recomendadas com critério de saída
- [ ] Próxima ação imediata clara
- [ ] Sinais de validação registrados
- [ ] Timestamp ISO8601

### Validação Final
- [ ] Confirmação explícita do usuário antes do envio
- [ ] Pacote salvo em `projects/{name}/milliuma-handoff-{timestamp}.yaml`
- [ ] Usuário informado da squad downstream

---

## Sinais de Bloqueio (RETORNAR ao agente especialista)

🚫 Qualquer placeholder genérico tipo "TBD", "a definir", "..."
🚫 Métricas sem números ou critério
🚫 Personas tipo "qualquer pessoa que precise"
🚫 Diagnóstico sem evidência citada
🚫 Aprovação ausente ou implícita
🚫 Squads recomendadas sem justificativa

Se qualquer sinal de bloqueio aparecer, o `genesis-chief` **devolve** ao agente especialista e exige correção antes do handoff.
