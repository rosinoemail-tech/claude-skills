---
name: consult-gpt
type: tool
backend: playwright_mcp
platform: chatgpt
url: https://chatgpt.com
model: GPT-5.5 (Auto)
role: devils_advocate
---

# Tool: consult-gpt

Consulta o ChatGPT via automação de browser (Playwright MCP) para obter uma **segunda perspectiva** sobre um brief, hipótese ou diagnóstico.

## Papel do ChatGPT no Sistema

O ChatGPT é configurado como **devil's advocate**:
- Encontra furos lógicos
- Aponta assumptions perigosas
- Contra-argumenta de forma construtiva
- Identifica riscos não-óbvios

## Sessão Persistente

A conta utilizada é `rosinoemail@gmail.com` (perfil: Rosino almeida Go). A sessão é mantida persistente pelo Playwright MCP — não é necessário relogar a cada uso.

## Sequência de Chamada (Playwright MCP)

### Passo 1 — Navegar para Nova Conversa
```
mcp__playwright__browser_navigate(url: "https://chatgpt.com")
```

### Passo 2 — Aguardar Página Carregar
```
mcp__playwright__browser_wait_for(time: 2)
```

### Passo 3 — Capturar Snapshot e Localizar Textbox
```
mcp__playwright__browser_snapshot()
```
Identifique o textbox via `role="textbox"` com label "Converse com o ChatGPT". Se um menu de seleção de modelo abrir sozinho, pressione Escape primeiro:
```
mcp__playwright__browser_press_key(key: "Escape")
```

### Passo 4 — Digitar e Enviar Prompt
```
mcp__playwright__browser_type(
  target: "{ref do textbox}",
  text: "{prompt completo}",
  submit: true
)
```

### Passo 5 — Aguardar Resposta
```
mcp__playwright__browser_wait_for(time: 8)
```

Tempo pode variar (5-15s). Se a resposta for longa, espere mais.

### Passo 6 — Extrair Resposta
```
mcp__playwright__browser_evaluate(function: "() => {
  const messages = document.querySelectorAll('[data-message-author-role=\"assistant\"]');
  if (messages.length === 0) return 'NO_RESPONSE';
  return messages[messages.length - 1].innerText;
}")
```

## Template de Prompt para Devil's Advocate

```
CONTEXTO: {breve descrição do projeto/situação}

BRIEF/DIAGNÓSTICO ATUAL:
{conteúdo a ser criticado}

TAREFA:
Aja como devil's advocate experiente. Aponte:
1. Os 3 maiores furos lógicos neste brief
2. As 3 assumptions mais perigosas que estão sendo feitas
3. Os riscos que o autor pode não estar enxergando

Seja brutal mas construtivo. Não suavize. Justifique cada ponto com lógica clara.
```

## Tratamento de Erros

- **NO_RESPONSE** → aguarde mais 5s e tente extrair de novo
- **Sessão deslogada** → notifique o usuário: *"Sessão do ChatGPT expirou, faça login manual"*
- **Rate limit / mensagem de erro do ChatGPT** → capture o texto do erro e devolva ao chamador
- **Mais de 30s sem resposta** → cancele e reporte timeout

## Boas Práticas

1. **Um prompt por consulta** — não emende perguntas
2. **Nova conversa por chamada** — limpe contexto navegando para `chatgpt.com` raiz
3. **Não cole a resposta bruta ao usuário** — o agente que chamou (`idealizer` ou `strategist`) deve curar
4. **Logue** cada chamada com timestamp para debug

## Limitações Conhecidas

- UI do ChatGPT pode mudar — se os seletores quebrarem, atualizar este documento
- Sessão pode expirar periodicamente — login manual necessário
- Sem paralelismo — uma chamada por vez
