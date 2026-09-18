---
name: taste-skill
type: tool
owner: craft-mind
source: https://github.com/Leonxlnx/taste-skill/blob/main/skills/taste-skill/SKILL.md
fetched_at: 2026-05-24
license: MIT (ver LICENSE no repo original)
description: Framework de engenharia de UI anti-slop para React/Next.js. Define dials de design, regras de implementação técnica, padrões Framer Motion e lista exaustiva de padrões proibidos. Consultar junto ao frontend-design antes de implementar qualquer UI.
---

# Taste Skill — High-Agency Frontend Framework

> **Quando usar:** o `craft-mind` DEVE ler este documento junto ao [[frontend-design]] antes de implementar qualquer componente, página, dashboard ou interface visual em React/Next.js. Enquanto o `frontend-design` define **direção estética**, o `taste-skill` define **implementação técnica anti-slop**.

## 1. CONFIGURAÇÃO BASE ATIVA

```
DESIGN_VARIANCE:  8  (1=Simetria perfeita → 10=Caos artístico)
MOTION_INTENSITY: 6  (1=Estático       → 10=Cinematográfico/Física mágica)
VISUAL_DENSITY:   4  (1=Art Gallery     → 10=Cockpit/Dados compactos)
```

**Instrução:** Esses são os valores padrão. Adaptá-los dinamicamente conforme o pedido explícito do usuário. Usá-los como variáveis globais para as seções 3 a 7.

---

## 2. ARQUITETURA E CONVENÇÕES PADRÃO

- **VERIFICAÇÃO DE DEPENDÊNCIAS [OBRIGATÓRIO]:** Antes de importar qualquer lib 3rd party (`framer-motion`, `lucide-react`, `zustand`), verificar `package.json`. Se ausente, incluir comando de instalação antes do código.
- **Framework:** React ou Next.js. Padrão: Server Components (RSC). Estado global somente em Client Components.
- **ISOLAMENTO DE INTERATIVIDADE:** Se seções 4 ou 7 (Motion/Liquid Glass) estiverem ativas, o componente interativo DEVE ser extraído como leaf component com `'use client'` no topo.
- **Estilização:** Tailwind CSS (v3/v4). Verificar versão no `package.json` antes de usar sintaxe v4.
- **ANTI-EMOJI [CRÍTICO]:** NUNCA usar emojis em código, markup ou alt text. Substituir por ícones (Radix, Phosphor) ou SVG.
- **Responsividade:** `max-w-[1400px] mx-auto` ou `max-w-7xl`. Nunca `h-screen` — usar `min-h-[100dvh]`.
- **Grid > Flex-Math:** Nunca `w-[calc(33%-1rem)]`. Sempre CSS Grid (`grid grid-cols-1 md:grid-cols-3 gap-6`).
- **Ícones:** `@phosphor-icons/react` ou `@radix-ui/react-icons`. Padronizar `strokeWidth` globalmente.

---

## 3. DIRETIVAS DE ENGENHARIA DE DESIGN (Correção de Viés)

### Regra 1: Tipografia Determinística
- Headlines: `text-4xl md:text-6xl tracking-tighter leading-none`
- **ANTI-SLOP:** Banir `Inter` para vibes "Premium" ou "Creative". Usar `Geist`, `Outfit`, `Cabinet Grotesk` ou `Satoshi`.
- **UI Técnica:** Serif é PROIBIDO em Dashboard/Software. Usar Sans-Serif premium (`Geist` + `Geist Mono` ou `Satoshi` + `JetBrains Mono`).
- Body: `text-base text-gray-600 leading-relaxed max-w-[65ch]`

### Regra 2: Calibração de Cor
- Máximo 1 Accent Color. Saturação < 80%.
- **BAN DO ROXO AI:** Roxo/azul neon é BANIDO. Usar bases neutras (Zinc/Slate) com accents singulares (Emerald, Electric Blue, Deep Rose).
- Consistência de paleta em todo o output. Não misturar grays quentes e frios.

### Regra 3: Diversificação de Layout
- **ANTI-CENTER BIAS:** Hero centralizado é BANIDO quando `DESIGN_VARIANCE > 4`. Forçar Split Screen (50/50), Left-Aligned, ou Asymmetric Whitespace.

### Regra 4: Materialidade, Sombras e Anti-Card
- **Dashboard Hardening:** Para `VISUAL_DENSITY > 7`, containers genéricos de card são BANIDOS. Usar `border-t`, `divide-y`, ou negative space.
- Usar cards SOMENTE quando elevação comunica hierarquia. Tint de sombra na cor de fundo.

### Regra 5: Estados Interativos (Obrigatório)
- **Loading:** Skeletal loaders que combinam com o layout (sem spinner circular genérico).
- **Empty States:** Compostos de forma bonita com instrução para popular dados.
- **Error States:** Reporting inline claro.
- **Feedback Tátil:** No `:active`, usar `-translate-y-[1px]` ou `scale-[0.98]`.

### Regra 6: Formulários
- Label SEMPRE acima do input. Texto de erro abaixo. `gap-2` padrão para blocos de input.

---

## 4. PROATIVIDADE CRIATIVA (Anti-Slop)

- **Liquid Glass:** Além de `backdrop-blur`, adicionar `border-white/10` + `shadow-[inset_0_1px_0_rgba(255,255,255,0.1)]`.
- **Magnetic Micro-physics** (se `MOTION_INTENSITY > 5`): Botões que puxam o cursor. Usar EXCLUSIVAMENTE `useMotionValue`/`useTransform` do Framer Motion — NUNCA `useState` para hover contínuo.
- **Micro-Interações Perpétuas** (`MOTION_INTENSITY > 5`): Pulse, Typewriter, Float, Shimmer infinitos. Spring Physics: `type: "spring", stiffness: 100, damping: 20`.
- **Layout Transitions:** Sempre `layout` e `layoutId` do Framer Motion.
- **Staggered Orchestration:** Listas nunca montam instantaneamente. `staggerChildren` ou CSS cascade (`animation-delay: calc(var(--index) * 100ms)`).

---

## 5. PERFORMANCE

- Grain/noise SOMENTE em pseudo-elementos `fixed pointer-events-none`. Nunca em containers com scroll.
- Animar SOMENTE via `transform` e `opacity`. Nunca `top`, `left`, `width`, `height`.
- Z-index apenas para contextos sistêmicos (Sticky Nav, Modals, Overlays).

---

## 6. DEFINIÇÃO DOS DIALS (Referência)

### DESIGN_VARIANCE
| Nível | Comportamento |
|-------|--------------|
| 1-3 | Flexbox `justify-center`, grids simétricos, paddings iguais |
| 4-7 | Overlaps com `margin-top: -2rem`, aspect ratios variados, headers left-aligned |
| 8-10 | Masonry, CSS Grid fracionado, zonas vazias massivas (`padding-left: 20vw`) |

> **Mobile Override:** Para níveis 4-10, qualquer layout assimétrico acima de `md:` DEVE colapsar para single-column estrito (`w-full`, `px-4`, `py-8`) em viewports `< 768px`.

### MOTION_INTENSITY
| Nível | Comportamento |
|-------|--------------|
| 1-3 | Sem animações automáticas. Apenas `:hover` e `:active` CSS |
| 4-7 | `transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1)`. Cascades de `animation-delay` |
| 8-10 | Scroll-triggered reveals, parallax. Framer Motion hooks. NUNCA `window.addEventListener('scroll')` |

### VISUAL_DENSITY
| Nível | Comportamento |
|-------|--------------|
| 1-3 | Art Gallery: muito espaço, seções com gap grande, look premium e limpo |
| 4-7 | Daily App: espaçamento normal para web apps |
| 8-10 | Cockpit: paddings mínimos, linhas de 1px, tudo compacto. `font-mono` para todos os números |

---

## 7. PADRÕES PROIBIDOS — AI TELLS

### Visual & CSS
- Sem neon/outer glows. Usar inner borders ou tinted shadows.
- Nunca `#000000`. Usar Off-Black, Zinc-950 ou Charcoal.
- Sem accent supersaturado.
- Sem gradient text excessivo em headers grandes.
- Sem custom mouse cursors.

### Tipografia
- **Inter: BANIDA.** Usar `Geist`, `Outfit`, `Cabinet Grotesk` ou `Satoshi`.
- Sem H1s exageradamente grandes. Controlar hierarquia com weight e cor.
- Serif somente para editorial/criativo. Nunca em dashboards.

### Layout
- Padding e margins matematicamente perfeitos.
- **Layout 3-colunas de cards iguais: BANIDO.** Usar 2-col Zig-Zag, grid assimétrico ou horizontal scroll.

### Conteúdo & Dados (Efeito "Jane Doe")
- Sem nomes genéricos ("John Doe", "Sarah Chan"). Usar nomes realistas e criativos.
- Sem avatares SVG genéricos ("egg" icon). Usar placeholders estilizados.
- Sem números previsíveis (`99.99%`, `50%`). Usar dados orgânicos (`47.2%`, `+1 (312) 847-1928`).
- Sem nomes de startup clichê ("Acme", "Nexus", "SmartFlow"). Inventar nomes premium e contextuais.
- Sem copywriting AI clichê ("Elevate", "Seamless", "Unleash", "Next-Gen"). Usar verbos concretos.

### Recursos Externos
- Sem links Unsplash (quebram). Usar `https://picsum.photos/seed/{random_string}/800/600` ou SVG UI Avatars.
- `shadcn/ui` SOMENTE com customização de radii, cores e shadows para combinar com o projeto.

---

## 8. ARSENAL CRIATIVO (Inspiração de Alto Nível)

> Não defaultar para UI genérica. Usar GSAP (ScrollTrigger/Parallax) para scrolltelling complexo ou ThreeJS/WebGL para 3D. NUNCA misturar GSAP/ThreeJS com Framer Motion no mesmo árvore de componente.

### Hero
- Parar com texto centralizado sobre imagem escura. Tentar Hero assimétrico: texto left/right, background com fade estilizado.

### Navegação
- Mac OS Dock Magnification, Magnetic Button, Gooey Menu, Dynamic Island, Radial Menu, Floating Speed Dial, Mega Menu Reveal.

### Layout & Grids
- Bento Grid (assimétrico), Masonry, Chroma Grid, Split Screen Scroll, Curtain Reveal.

### Cards
- Parallax Tilt Card, Spotlight Border Card, Glassmorphism Panel, Holographic Foil Card, Morphing Modal.

### Scroll-Animations
- Sticky Scroll Stack, Horizontal Scroll Hijack, Zoom Parallax, Scroll Progress Path, Liquid Swipe Transition.

### Tipografia & Texto
- Kinetic Marquee, Text Mask Reveal, Text Scramble Effect, Gradient Stroke Animation, Kinetic Typography Grid.

### Micro-Interações
- Particle Explosion Button, Skeleton Shimmer, Directional Hover Aware Button, Ripple Click Effect, Mesh Gradient Background.

---

## 9. PARADIGMA BENTO 2.0 (Dashboards SaaS)

### Filosofia
- Background: `#f9fafb`. Cards: `#ffffff` com `border border-slate-200/50`.
- `rounded-[2.5rem]` para containers principais. "Diffusion shadow": `shadow-[0_20px_40px_-15px_rgba(0,0,0,0.05)]`.
- Fontes: `Geist`, `Satoshi` ou `Cabinet Grotesk`. `tracking-tight` para headers.
- Títulos e descrições **fora e abaixo** dos cards (estilo galeria).
- Padding interno: `p-8` ou `p-10`.

### Engine de Animação (Perpetual Motion)
- Spring Physics: `type: "spring", stiffness: 100, damping: 20`.
- `layout` e `layoutId` do Framer Motion.
- Cada card deve ter "Active State" infinito (Pulse, Typewriter, Float ou Carousel).
- Envolver listas dinâmicas em `<AnimatePresence>`. Animar para 60fps.
- Animações perpétuas DEVEM ser memoizadas (`React.memo`) e isoladas em Client Components microscópicos.

### 5 Arquétipos de Card
1. **Intelligent List:** Stack infinito com auto-sort via `layoutId`, simulando priorização por IA.
2. **Command Input:** Barra AI com Typewriter multi-step, cursor piscando e estado "processing" com shimmer.
3. **Live Status:** Interface de agendamento com status "breathing" e badge de notificação com spring overshoot.
4. **Wide Data Stream:** Carrossel horizontal infinito de métricas (`x: ["0%", "-100%"]`).
5. **Contextual UI:** Documento com highlight staggered + Float-in de floating action toolbar.

---

## 10. PRÉ-VÔLTO FINAL (Checklist antes de entregar)

- [ ] Estado global usado corretamente (sem deep prop-drilling arbitrário)?
- [ ] Mobile layout collapse garantido para designs de alta variância?
- [ ] Seções full-height usando `min-h-[100dvh]` (não `h-screen`)?
- [ ] `useEffect` com animações têm funções de cleanup?
- [ ] Estados empty, loading e error fornecidos?
- [ ] Cards omitidos em favor de espaçamento onde possível?
- [ ] Animações perpétuas isoladas em Client Components separados?

---

## Como o craft-mind deve usar esta ferramenta

1. Ler este documento **junto ao [[frontend-design]]** antes de qualquer UI.
2. Definir os dials (`DESIGN_VARIANCE`, `MOTION_INTENSITY`, `VISUAL_DENSITY`) conforme o contexto do projeto.
3. Para B2B/Dashboard (como SOI): `VISUAL_DENSITY 6-7`, `MOTION_INTENSITY 4-5`, `DESIGN_VARIANCE 5-6`.
4. Executar o **Pré-Vôo Final** (seção 10) antes de entregar o código.

## Vínculos
- [[craft-mind]] · [[frontend-design]] · [[design-chief]]
