---
name: model-router
type: tool
owner: genesis-chief
created_at: 2026-05-24
description: Guia de roteamento de modelo por tipo de tarefa e squad. Consultado pelo genesis-chief no diagnóstico de entrada para recomendar Claude, Gemini ou GPT antes de acionar qualquer squad.
---

# Model Router — Qual IA usar para cada tarefa

> **Quando usar:** o `genesis-chief` consulta este documento ao detectar o tipo de demanda e recomenda ao usuário qual modelo (ou combinação) é mais adequado ANTES de acionar a squad especializada.

---

## Perfil de Cada Modelo

| Modelo | Ponto forte | Ponto fraco |
|---|---|---|
| **Claude** (você está aqui) | Raciocínio multi-step, seguir instruções complexas, **código e backend (primário)**, julgamento nuançado, rodar as squads | Pode convergir para respostas "seguras" demais |
| **Gemini 3.1 Pro** | Contexto enorme (ler muito código/doc de uma vez), decomposição estruturada, tabelas, síntese de pesquisa, multimodal (PDF, imagem) | Menos "opinativo", às vezes genérico em criatividade |
| **GPT-5.5** | Ideação criativa, devil's advocate, hooks/copy/headlines, naming, conhecimento cultural amplo, pensamento contrarian | Menos preciso em instruções longas e complexas |

---

## Roteamento por Tipo de Tarefa

### Orquestração e Raciocínio
| Tarefa | Modelo | Motivo |
|---|---|---|
| Rodar qualquer squad do AIOS | **Claude** | Segue protocolo de debate e instruções multi-step |
| Diagnóstico de projeto existente (pouco código) | **Claude** | Julgamento + planejamento de fases |
| Diagnóstico de projeto existente (muito código/docs para ler) | **Gemini** | Contexto window superior para ingestão de volume |
| Plano de fases e priorização | **Claude** | Raciocínio sequencial e dependências |

### Gênese e Estratégia
| Tarefa | Modelo | Motivo |
|---|---|---|
| Ideação de projeto novo | **Claude** lidera, **GPT** desafia, **Gemini** estrutura | Padrão já aplicado no idealizer |
| Validação de brief/plano | **GPT** (devil's advocate) + **Gemini** (análise estruturada) | Perspectivas opostas e complementares |
| Análise de mercado e concorrência | **Gemini** | Síntese estruturada de dados e contexto amplo |
| Posicionamento estratégico | **Claude** | Nuance e julgamento > volume de dados |

### Brand e Identidade
| Tarefa | Modelo | Squad |
|---|---|---|
| Arquitetura de brand (equity, posicionamento) | **Claude** | brand-squad |
| Pesquisa de mercado para embasar brand | **Gemini** | brand-squad |
| Naming criativo, taglines, conceitos | **GPT** | brand-squad |
| Validação do posicionamento (furos, riscos) | **GPT** (contrarian) | brand-squad |

### Copy e Comunicação
| Tarefa | Modelo | Squad |
|---|---|---|
| Copy longo (VSL, carta de vendas, email sequence) | **Claude** | copy-master |
| Headlines, hooks, subject lines, bullets | **GPT** | copy-master |
| Estrutura de funil e sequência lógica | **Claude** | copy-master |
| Variações criativas de mesmo copy | **GPT** | copy-master |
| Análise de copy concorrente | **Gemini** | copy-master |

### Design e UI
| Tarefa | Modelo | Squad |
|---|---|---|
| Direção estética, tone, differentiation | **Claude** (com frontend-design + taste-skill) | milliuma / design-chief |
| Implementação React/Next.js | **Claude** | milliuma / craft-mind |
| Auditoria visual de interface existente (com screenshot) | **Gemini** | milliuma / design-chief |
| Referências de design, benchmarking visual | **GPT** | milliuma / design-chief |

### Tráfego e Performance
| Tarefa | Modelo | Squad |
|---|---|---|
| Estratégia de mídia paga | **Claude** | traffic-masters |
| Análise de dados de campanha / métricas | **Gemini** | traffic-masters |
| Ideação de criativos e ângulos de copy | **GPT** | traffic-masters |
| Otimização de budget e alocação | **Claude** | traffic-masters |

### Advisory e Decisão Executiva
| Tarefa | Modelo | Squad |
|---|---|---|
| Análise sistêmica de decisão (Dalio/Munger) | **Claude** | advisory-board |
| Stress-test da decisão (e se estiver errado?) | **GPT** | advisory-board |
| Decomposição estruturada de opções | **Gemini** | advisory-board |
| Síntese final e recomendação | **Claude** | advisory-board |

### Storytelling e Narrativa
| Tarefa | Modelo | Squad |
|---|---|---|
| Estrutura de narrativa e arco | **Claude** | storytelling |
| Criatividade e variações de história | **GPT** | storytelling |
| Análise de audiência e contexto cultural | **Gemini** | storytelling |

### Hormozi / Oferta e Monetização
| Tarefa | Modelo | Squad |
|---|---|---|
| Construção de oferta e precificação | **Claude** | hormozi-squad |
| Ideação de bônus, garantias, ângulos | **GPT** | hormozi-squad |
| Análise de mercado e benchmarking de preço | **Gemini** | hormozi-squad |

### Dados e Analytics
| Tarefa | Modelo | Squad |
|---|---|---|
| Análise de dados, dashboards, KPIs | **Gemini** | data-squad |
| Estratégia de crescimento baseada em dados | **Claude** | data-squad |
| Interpretação de métricas de comunidade | **Gemini** | data-squad |

### Cybersecurity
| Tarefa | Modelo | Squad |
|---|---|---|
| Análise de vulnerabilidade e código | **Claude** | cybersecurity |
| Leitura de logs e relatórios extensos | **Gemini** | cybersecurity |
| Pesquisa de exploits e CVEs | **Gemini** | cybersecurity |
| Estratégia defensiva e arquitetura | **Claude** | cybersecurity |

### Código e Desenvolvimento (AIOX)
| Tarefa | Modelo | Squad |
|---|---|---|
| Geração de código (frontend, backend, scripts) | **Claude** ✦ primário absoluto | AIOX |
| Arquitetura e design de sistema | **Claude** | AIOX |
| Implementação de API, banco de dados, serviços | **Claude** | AIOX |
| Debugging e resolução de erros | **Claude** | AIOX |
| Revisão de código e sugestões | **Claude** | AIOX |
| Leitura de codebase grande para diagnóstico inicial | **Gemini** | AIOX |
| Documentação técnica | **Gemini** | AIOX |

---

## Regras Rápidas (quando em dúvida)

```
Precisa escrever código ou backend?                     → Claude (sempre)
Precisa seguir instrução complexa ou rodar uma squad?   → Claude
Precisa ler muito de uma vez (codebase, docs, logs)?    → Gemini
Precisa de criatividade, contrarian ou naming?          → GPT
Precisa de análise estruturada ou tabela?               → Gemini
Precisa de julgamento nuançado ou síntese final?        → Claude
```

---

## Combinações de Alta Performance

| Cenário | Combinação |
|---|---|
| Validação de ideia nova | Claude (lidera) → GPT (fura) → Gemini (estrutura) |
| Auditoria de projeto existente grande | Gemini (ingere) → Claude (planeja) |
| Copy + validação | Claude (escreve) → GPT (varia hooks) → Claude (síntese) |
| Decisão executiva de alto risco | Claude (análise) → GPT (stress-test) → Gemini (dados) → Claude (decide) |
| Design de UI nova | Claude (direção) + Gemini (referências visuais via imagem) → Claude (implementa) |

---

## Como o genesis-chief usa este documento

1. Ao receber uma demanda, identificar o **tipo de tarefa** na tabela acima.
2. Recomendar ao usuário: *"Para esta tarefa, recomendo [modelo]. Quer que eu use [alternativa] para algum ponto específico?"*
3. Se a demanda for composta (ex: estratégia + copy + dados), mapear cada parte para o modelo ideal e propor uma sequência.
4. Não forçar — se o usuário preferir outro modelo, respeitar e seguir.

## Vínculos
- [[genesis-chief]] · [[idealizer]] · [[strategist]] · [[consult-gpt]] · [[consult-gemini]]
