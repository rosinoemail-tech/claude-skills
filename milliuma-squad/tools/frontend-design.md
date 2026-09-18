---
name: frontend-design
type: tool
owner: craft-mind
source: https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md
fetched_at: 2026-05-15
license: ver LICENSE.txt no repo original
description: Princípios anti-AI-slop para criar interfaces frontend distintivas, production-grade, com forte identidade visual. Consultar antes de implementar qualquer UI.
---

# Frontend Design — Skill da Anthropic

> **Quando usar:** o `craft-mind` (e por extensão o `genesis-chief` quando age sozinho) DEVE ler este documento antes de implementar qualquer componente, página, dashboard ou interface visual. Ele existe para evitar que o Claude caia no "AI slop" automático (Inter, cinzas tímidos, gradientes roxos, layouts genéricos).

## Princípios

### 1. Design Thinking primeiro
Antes de codar, comprometer-se com uma direção estética **EXTREMA**:
- **Purpose:** que problema essa interface resolve? Quem usa?
- **Tone:** escolha um extremo — brutalmente minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian, etc. Use como inspiração mas crie uma direção autêntica.
- **Constraints:** framework, performance, acessibilidade.
- **Differentiation:** o que torna isso INESQUECÍVEL? Qual a UMA coisa que o usuário vai lembrar?

> CRÍTICO: escolha uma direção conceitual clara e execute com precisão. Maximalismo bold e minimalismo refinado funcionam — a chave é INTENCIONALIDADE, não intensidade.

### 2. Tipografia
- Fontes BELAS, ÚNICAS, INTERESSANTES.
- **EVITAR:** Arial, Inter, Roboto, system fonts, "Space Grotesk" (a fonte que toda IA escolhe).
- Parear **display font distintiva** com **body font refinada**.

### 3. Cor & Tema
- Comprometer com uma estética coesa.
- CSS variables para consistência.
- **Cores dominantes com accents bem marcados** > paletas tímidas e uniformemente distribuídas.

### 4. Motion
- Animações para efeitos e micro-interações.
- CSS-only quando possível (HTML).
- Motion library para React quando disponível.
- Foco em momentos de alto impacto: UMA page-load bem orquestrada com staggered reveals (animation-delay) cria mais delight que micro-interações dispersas.
- Scroll-triggering e hover states que SURPREENDEM.

### 5. Composição Espacial
- Layouts **inesperados**.
- Assimetria. Overlap. Diagonal flow. Grid-breaking.
- Generoso negative space OU densidade controlada.

### 6. Backgrounds & Visual Details
- Atmosfera e profundidade > solid colors padrão.
- Adicionar efeitos contextuais e texturas.
- Formas criativas: **gradient meshes, noise textures, geometric patterns, layered transparencies, dramatic shadows, decorative borders, custom cursors, grain overlays**.

## ❌ NUNCA fazer

- Fontes genéricas: Inter, Roboto, Arial, system fonts
- Esquemas batidos: roxo/gradient em fundo branco
- Layouts e componentes previsíveis
- Designs cookie-cutter sem character contextual
- Convergir em escolhas comuns entre projetos (ex: Space Grotesk repetido)

## Postura mental

> "Interpret creatively and make unexpected choices that feel genuinely designed for the context. No design should be the same. Vary between light and dark themes, different fonts, different aesthetics."

> "Match implementation complexity to the aesthetic vision. Maximalist designs need elaborate code with extensive animations and effects. Minimalist or refined designs need restraint, precision, and careful attention to spacing, typography, and subtle details. Elegance comes from executing the vision well."

> "Claude is capable of extraordinary creative work. Don't hold back, show what can truly be created when thinking outside the box and committing fully to a distinctive vision."

## Como o craft-mind deve usar esta ferramenta

1. **Antes de implementar QUALQUER UI**, ler este documento.
2. **Forçar a si mesmo** a responder as 4 perguntas do "Design Thinking" (Purpose, Tone, Constraints, Differentiation) — escrever, não pensar mentalmente.
3. **Auto-checklist anti-slop antes de cada commit:**
   - [ ] Estou usando Inter? (se sim, justificar ou trocar)
   - [ ] Background é solid color? (se sim, justificar ou adicionar atmosfera)
   - [ ] Paleta é tímida e distribuída? (se sim, identificar dominante e accent)
   - [ ] Existe UM elemento memorable? (se não, criar)
4. Para contextos B2B densos (dashboards, painéis admin), aplicar **com adaptação** — minimalismo refinado costuma servir mais que maximalismo. Mas continuar fugindo do "AI slop" automático.

## Adaptação para SOI (caso de uso atual)

- **Dashboard B2B usado 8h/dia** = minimalismo refinado, NÃO maximalismo.
- Mas mesmo no minimalismo refinado: trocar Inter, adicionar atmosfera no bg, usar cyan SOI como dominante (não tímido), criar UM hero element memorável.
