---
name: consult-gemini
type: tool
backend: playwright_mcp
platform: gemini
url: https://gemini.google.com
model: Gemini 3.1 Pro
role: structured_analyst
---

# Tool: consult-gemini

Consulta o Gemini 3.1 Pro via automação de browser (Playwright MCP) para obter uma **análise estruturada** de um brief, hipótese ou diagnóstico.

## Papel do Gemini no Sistema

O Gemini é configurado como **analista estruturado**:
- Decompõe sistematicamente
- Avalia viabilidade técnica e de mercado
- Identifica dependências críticas
- Sugere perguntas a fazer antes de decidir

## Sessão Persistente

A conta utilizada é `rosinoemail@gmail.com` (Rosino almeida). Sessão Google já logada via Playwright MCP — não é necessário relogar.

## Configuração de Modo

O Gemini deve estar no modo **Pro** (não Rápido). Para garantir:

1. Após navegar, capture snapshot
2. Se o seletor de modo mostrar "Rápido", clique nele e selecione "Pro"
3. Verifique que o seletor agora exibe "Pro" antes de enviar o prompt

## Sequência de Chamada (Playwright MCP)

### Passo 1 — Navegar
```
mcp__playwright__browser_navigate(url: "https://gemini.google.com")
```

### Passo 2 — Aguardar Carregar
```
mcp__playwright__browser_wait_for(time: 2)
```

### Passo 3 — Verificar/Trocar para Pro
```
mcp__playwright__browser_snapshot()
```

Se o botão "Abrir seletor de modo" exibe "Rápido":
```
mcp__playwright__browser_click(target: "{ref do seletor de modo}")
mcp__playwright__browser_snapshot()
mcp__playwright__browser_click(target: "{ref da opção Pro}")
```

### Passo 4 — Digitar e Enviar
```
mcp__playwright__browser_type(
  target: "{ref do textbox 'Insira um comando para o Gemini'}",
  text: "{prompt completo}",
  submit: true
)
```

### Passo 5 — Aguardar Resposta
```
mcp__playwright__browser_wait_for(time: 12)
```

**Atenção:** Gemini Pro tende a ser mais lento que o ChatGPT. Espere mais (10-20s).

### Passo 6 — Extrair Resposta
```
mcp__playwright__browser_evaluate(function: "() => {
  const responses = document.querySelectorAll('message-content, .model-response-text, [data-test-id=\"response-content\"]');
  if (responses.length === 0) {
    const all = document.querySelectorAll('div');
    for (const d of all) {
      if (d.innerText && d.innerText.length > 50 && d.innerText.length < 5000) {
        return d.innerText;
      }
    }
    return 'NO_RESPONSE';
  }
  return responses[responses.length - 1].innerText;
}")
```

## Template de Prompt para Análise Estruturada

```
CONTEXTO: {breve descrição do projeto/situação}

CONTEÚDO A ANALISAR:
{brief ou diagnóstico}

TAREFA:
Faça análise estruturada cobrindo:

1. VIABILIDADE TÉCNICA
   - Complexidade real de execução
   - Tecnologias críticas envolvidas
   - Gaps técnicos prováveis

2. VIABILIDADE DE MERCADO
   - Tamanho de oportunidade
   - Concorrência existente
   - Barreira de entrada

3. DEPENDÊNCIAS CRÍTICAS
   - O que precisa estar pronto antes de cada fase
   - Recursos não-óbvios necessários

4. SEQUÊNCIA LÓGICA RECOMENDADA
   - Que fases fariam sentido e em que ordem

5. PERGUNTAS CRÍTICAS NÃO RESPONDIDAS
   - 3 a 5 perguntas que precisam de resposta antes de avançar

Use bullets. Seja concreto, não genérico.
```

## Tratamento de Erros

- **NO_RESPONSE** → aguarde mais 10s e re-extraia
- **Sessão Google expirou** → notifique: *"Faça login no Gemini novamente"*
- **Modo Rápido ativo por engano** → corrija e re-envie o prompt
- **Timeout >40s** → cancele e reporte

## Boas Práticas

1. **Nova conversa por chamada** — o Gemini cria automaticamente uma nova quando você navega para a raiz
2. **Confirme o modo Pro** antes de cada chamada importante
3. **Não cole a resposta bruta ao usuário** — o agente chamador deve curar
4. **Use o Gemini para decomposição**, não para criatividade pura — esse é o papel dele

## Limitações Conhecidas

- Modo Pro pode reverter para Rápido em sessões novas — verificar sempre
- UI do Gemini muda com frequência — atualizar seletores conforme necessário
- Sessão Google pode pedir reautenticação periodicamente
- Sem paralelismo — uma chamada por vez
