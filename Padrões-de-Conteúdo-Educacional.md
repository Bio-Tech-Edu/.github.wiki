# 🧬 Padrões de Conteúdo Educacional

> Como criar, revisar e publicar OADs (Objetos de Aprendizagem Digitais) e REAs (Recursos Educacionais Abertos) na comunidade Bio+Tech EduDesign, promovendo a **Aprendizagem Significativa**.

---

## 📖 Sumário
1. [Princípios de Design Educacional](#-princípios-de-design-educacional)
2. [Anatomia de um OAD (Exemplo Prático)](#-anatomia-de-um-oad-exemplo-prático)
3. [Diretrizes Técnicas e Código Base](#-diretrizes-técnicas-e-código-base)
4. [Checklist de Publicação](#-checklist-de-publicação)

---

## 📐 Anatomia de um OAD

Todo OAD da comunidade possui esta estrutura mínima:

```oad-exemplo/ 
├── README.md # Apresentação pedagógica do objeto 
├── LICENSE # Licença aberta (MIT para código / CC BY-SA para conteúdo) 
├── assets/ # Imagens, ícones, mídia (otimizadas!) 
├── docs/ │ 
├── PLANO_DE_AULA.md # Guia do educador: objetivos, tempo, avaliação │ 
└── REFERENCIAS.md # Fontes científicas citadas 
└── src/ # Código interativo (quando houver)
```
---

## 🧠 Princípios de Design Educacional

Para que um OAD vá além da memorização e alcance a **Aprendizagem Significativa**, ele deve seguir três princípios básicos em nossa comunidade:
1. **Ancoragem:** O conteúdo deve se conectar à realidade do estudante (ex: ecossistemas locais, problemas do cotidiano).
2. **Agência:** O estudante não apenas "lê e clica em avançar", ele faz escolhas que impactam sua jornada.
3. **Integração Metodológica:** O código e o design da interface devem servir às metodologias (ABP, Storytelling, Gamificação), e não o contrário.

---

## ✍️ Padrões de escrita

| Regra | Exemplo |
|:---|:---|
| Linguagem clara e direta | ✅ "Dissolva o sal na água" / ❌ "Proceda à dissolução do soluto" |
| Frases curtas (máx. ~25 palavras) | Priorize uma ideia por frase |
| Voz ativa | ✅ "O estudante testa a hipótese" / ❌ "A hipótese é testada" |
| Termos técnicos sempre explicados | Na primeira ocorrência, defina entre parênteses |
| Exemplos contextualizados | Situações do cotidiano do público-alvo |

---

## 🔬 Rigor científico

1. **Toda afirmação científica** deve ser rastreável a uma fonte confiável (artigo, livro didático, portal oficial como SBQ, SBF, MEC).
2. **Simplificações didáticas** devem ser sinalizadas: *"modelo simplificado — na realidade..."*
3. Revisões de conteúdo científico passam obrigatoriamente por um(a) **Revisor(a) Pedagógico(a)** (ver [GOVERNANCE.md](https://github.com/Bio-Tech-Edu/.github/blob/main/GOVERNANCE.md)).

---

## 🏷️ Metadados obrigatórios de cada OAD

No `README.md` de cada repositório de OAD, inclua:

- **Disciplina e tema** (ex.: Química — Soluções)
- **Nível de ensino** (Ensino Médio, Técnico, Superior)
- **Competências BNCC** relacionadas (quando aplicável)
- **Duração estimada** de aplicação
- **Pré-requisitos** de conhecimento
- **Metodologia ativa** utilizada
- **Licença** do conteúdo

---

## 🚫 O que evitar

- ❌ Conteúdo gerado por IA **sem revisão humana especializada** (ver [[Uso Responsável de IA]])
- ❌ Imagens sem licença clara ou sem `alt-text`
- ❌ "Textão" sem recursos visuais de apoio
- ❌ Atividades sem feedback ao estudante
- ❌ Recursos que exigem internet de alta velocidade sem alternativa *offline*

---

## 📐 Anatomia de um OAD (Exemplo Prático)

Tomando como base nosso projeto padrão (*Equilíbrio Químico para o ENEM - Gov. MT*), todo OAD da comunidade possui a seguinte macroestrutura narrativa e técnica:

### 1. 📊 HUD (Heads-Up Display) e Progresso
* **Metodologia:** Gamificação.
* **O que deve ter:** Um cabeçalho fixo (`<header class="top-bar">`) contendo o nome/avatar do estudante, pontuação de experiência (⭐ XP), contador de vidas (❤️❤️❤️) e barra de progresso visual.
* **Objetivo:** Fornecer feedback constante sobre a evolução do estudante, reduzindo a ansiedade e orientando os próximos passos.

### 2. 🚀 Hero Section (Boas-vindas e Contextualização)
* **Metodologias:** Storytelling e Aprendizagem Baseada em Problemas (ABP).
* **O que deve ter:** 
  - Título instigante (ex: *"Domine o Equilíbrio Químico do Cerrado ao Pantanal"*).
  - Descrição clara da missão e das regras da jornada.
  - Seleção de Mentores ou Avatares (ex: escolher entre 5 cientistas brasileiras).
* **Objetivo:** Estabelecer a narrativa que dará sentido aos problemas que serão resolvidos, gerando empatia e representatividade.

### 3. 🗺️ A Trilha de Aprendizagem
* **Metodologia:** Gamificação e Pensamento Computacional (Algoritmos/Passo a passo).
* **O que deve ter:** Um mapa visual (`<div class="trail">`) dividido por missões temáticas (ex: biomas brasileiros) em vez de simples "Módulo 1, 2 e 3".
* **Objetivo:** Quebrar problemas complexos em etapas menores, garantindo que o estudante sinta que está avançando em uma jornada.

### 4. 🧩 Missões e Avaliação Formativa
* **Metodologia:** ABP e TDICs (Simulações/Quizzes).
* **O que deve ter:** Desafios estilo ENEM ancorados no problema central. Para cada erro ou acerto, um **feedback explicativo detalhado** deve ser gerado, não apenas um "X vermelho" ou "Certo verde".
* **Objetivo:** O erro faz parte do processo gamificado (perda de vidas, ganho menor de XP) e serve como momento de ensino, não apenas de punição.

### 5. 🎥 Apoio Teórico Sob Demanda
* **Metodologia:** Sala de Aula Invertida.
* **O que deve ter:** Seções opcionais de aprofundamento (videoaulas embutidas via `<iframe>`, pílulas de texto) disponíveis para o estudante consultar *antes* ou *durante* a resolução da missão.

---

## 💻 Diretrizes Técnicas e Código Base

Nossos OADs são construídos com foco em **acessibilidade** e **performance** (funcionamento em redes instáveis).

### Estrutura HTML Obrigatória:
- **Semântica:** Uso correto de `<header>`, `<section>`, `<footer>`.
- **Acessibilidade:** Todas as imagens devem conter o atributo `alt` descritivo.
- **Responsividade:** O uso da meta tag `viewport` é obrigatório para garantir o funcionamento em smartphones (dispositivo principal na rede pública).
- **Segurança e Vídeos Externos:** Utilizar `<meta name="referrer" content="strict-origin-when-cross-origin" />` para evitar erros de bloqueio de players externos (ex: YouTube) via CORS.

### Estrutura de Metadados e SEO (Exemplo):

```html
<title>Nome do OAD · Disciplina · Instituição Parceira</title>
<meta name="description" content="Descrição contendo as metodologias (Gamificação, ABP) e o objetivo (ENEM).">
```

---

➡️ **Veja também:** [[Metodologias Ativas]] · [[Guia de Acessibilidade]]