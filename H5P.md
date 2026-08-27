# 🧩 H5P — Conteúdo Interativo Educacional

> Guia da comunidade Bio+Tech EduDesign para criar, integrar e reutilizar conteúdos H5P em nossos OADs (Objetos de Aprendizagem Digitais) e REAs (Recursos Educacionais Abertos).

<div align="center">
<img src="https://github.com/Bio-Tech-Edu/.github/raw/main/profile/hero.png" width="70%">

*"Interatividade não é enfeite: é a diferença entre assistir e aprender."* 🌱
</div>

---

## 🌱 1. O que é H5P?

**H5P** (HTML5 Package) é um **padrão aberto e gratuito** para criação de conteúdos interativos na web. Foi criado em 2013 na Noruega e hoje é usado por milhões de educadoras(es) em todo o mundo — inclusive integrado nativamente ao Moodle desde a versão 3.9.

📖 *Fonte oficial:* [h5p.org](https://h5p.org)

### Por que a comunidade adota H5P?

| Motivo | Explicação |
|:---|:---|
| 🆓 **Aberto e gratuito** | Licença MIT, alinhado com nossa filosofia REA |
| 🧩 **Muitos tipos prontos** | +50 formatos interativos sem programar |
| 📱 **Responsivo** | Funciona em celular, tablet e desktop |
| ♿ **Acessível** | Suporte a leitores de tela e navegação por teclado |
| 🔄 **Reutilizável** | Arquivo `.h5p` funciona em qualquer plataforma compatível |
| 📦 **Independente de plataforma** | Moodle, WordPress, Drupal, Canvas, GitHub Pages |
| 🎯 **Pedagogia ativa** | Feedback imediato, gamificação, ramificações — casa com nossa metodologia |

---

## 🧬 2. Tipos de conteúdo H5P mais úteis na nossa comunidade

O H5P oferece mais de 50 tipos de interação. Abaixo, os **10 mais relevantes** para o trabalho da Bio+Tech EduDesign:

| # | Tipo H5P | Uso pedagógico | Exemplo em Química |
|:---:|:---|:---|:---|
| 1 | **Interactive Video** | Vídeo com pausas para quizzes | Vídeo do Le Chatelier com perguntas em pontos-chave |
| 2 | **Course Presentation** | Slides interativos com atividades | Trilha gamificada de Termoquímica |
| 3 | **Branching Scenario** | Narrativa com escolhas ramificadas | Dilema ético sobre uso de CRISPR |
| 4 | **Multiple Choice** | Questão de múltipla escolha com feedback | Questões estilo ENEM |
| 5 | **Fill in the Blanks** | Completar lacunas em texto | Equação química a completar |
| 6 | **Drag and Drop** | Arrastar elementos para categorias | Classificar reações endo/exotérmicas |
| 7 | **Mark the Words** | Marcar palavras-chave em texto | Identificar reagentes vs produtos |
| 8 | **Image Hotspots** | Pontos clicáveis em imagem | Diagrama de célula com organelas |
| 9 | **Quiz (Question Set)** | Conjunto de questões com relatório | Simulado ENEM de Cinética |
| 10 | **Summary** | Escolher a melhor síntese | Fixação conceitual após vídeo |

📚 *Catálogo completo:* [h5p.org/content-types-and-applications](https://h5p.org/content-types-and-applications)

---

## 🎯 3. Uso pedagógico — quando cada tipo brilha

### 3.1 Para **ancorar** um problema (início de missão ABP)
→ **Interactive Video** ou **Image Hotspots** com uma cena real (bioma, laboratório, cotidiano)

### 3.2 Para **investigação** ativa
→ **Drag and Drop**, **Mark the Words**, **Fill in the Blanks** — o(a) estudante manipula, não só lê

### 3.3 Para **consolidação** conceitual
→ **Summary** ou **Multiple Choice** com feedback formativo detalhado

### 3.4 Para **avaliação** somativa
→ **Quiz (Question Set)** com relatório de desempenho — ideal para simulados ENEM

### 3.5 Para **dilemas éticos** e formação crítica
→ **Branching Scenario** — permite que o(a) estudante experimente consequências de decisões

### 3.6 Para **trilhas gamificadas** completas
→ **Course Presentation** com múltiplos tipos aninhados + barra de progresso + XP

---

## ✅ 4. Boas práticas H5P na Bio+Tech EduDesign

### 4.1 Feedback formativo em TODA interação
❌ *"Errado. Tente novamente."*
✅ *"Não foi dessa vez! 💚 Lembre-se: o Kc considera apenas espécies em fase gasosa ou aquosa. Revise a Missão 1 e volte pra cá!"*

📖 Alinhado com o princípio 6 da [[Etica Pedagogica]] — cuidado com a subjetividade.

### 4.2 Direito ao erro e retomada
Configure **tentativas ilimitadas** por padrão. Bloqueio após 1 erro é prática rejeitada pela comunidade.

### 4.3 Acessibilidade obrigatória
- ✅ Alt-text em todas as imagens (ver [[Guia de Acessibilidade]])
- ✅ Contraste WCAG AA em textos e botões
- ✅ Navegação por teclado testada
- ✅ Transcrição textual para conteúdos em vídeo/áudio

### 4.4 Coerência estética com a marca
Aplique a paleta [[Identidade Visual]]:
- Azul petróleo `#1B3A5C` para títulos
- Turquesa `#5BC8C8` para destaques e botões
- Laranja `#E8862E` para elementos de energia/circuito
- Branco/gelo para fundos

### 4.5 Representatividade ancorada
Se usar avatares/personagens (comum em Branching Scenario e Course Presentation), inspire-se em **cientistas brasileiras reais** — como fazemos na trilha de Equilíbrio Químico (Johanna Döbereiner, Vanderlan Bolzani, Jaqueline Goes de Jesus, Celina Turchi, Sonia Guimarães).

### 4.6 Licença clara
Todo `.h5p` produzido pela comunidade deve declarar licença aberta compatível (preferencialmente **CC BY-SA 4.0** para conteúdo, **MIT** para código).

### 4.7 Publicar o `.h5p` como arquivo baixável
No repositório do OAD, coloque o arquivo `.h5p` em `/h5p/`. Isso permite que outros(as) educadores(as) **reutilizem e adaptem** — princípio central do REA.

---

## 🛠️ 5. Como criar seu primeiro H5P (passo a passo)

### 🅰️ Opção A — h5p.org (grátis, sem instalação)

1. Acesse [h5p.org](https://h5p.org) → clique em **Try it free**
2. Escolha um tipo (recomendo começar por **Multiple Choice**)
3. Preencha os campos → **Save**
4. Baixe o arquivo `.h5p` (botão **Reuse**)
5. Incorpore via `<iframe>` em qualquer página HTML

### 🅱️ Opção B — Moodle (integrado desde v3.9)

1. Em sua sala Moodle → **Adicionar atividade** → **H5P**
2. Envie o arquivo `.h5p` OU crie pelo **Content Bank** do Moodle
3. Configure notas e tentativas
4. Publique 🎉

📖 Guia detalhado: [Educare/Fiocruz — Moodle e H5P](https://educare.fiocruz.br/resource/show?id=bKErrQiE) · [Moodle.com — Como usar H5P no Moodle](https://moodle.com/pt-br/noticia/como-usar-o-h5p-no-moodle/)

### 🅲 Opção C — WordPress (plugin oficial)

1. Instale o plugin **H5P** no WordPress
2. Menu **H5P Content** → **Add New**
3. Escolha o tipo, edite e publique via shortcode `[h5p id="X"]`

📖 [h5p.org/wordpress](https://h5p.org/wordpress)

### 🅳 Opção D — GitHub Pages (nosso jeito preferido!)

Perfeito para nossos OADs em `bio-tech-edu.github.io`:

1. Crie o `.h5p` em [h5p.org](https://h5p.org) ou Moodle
2. Baixe o `.h5p` (Reuse)
3. Extraia como `.zip` (é o que é, por baixo do capô!)
4. Suba a pasta extraída em `/h5p/nome-atividade/` do repositório
5. Use a biblioteca [h5p-standalone](https://github.com/tunapanda/h5p-standalone) para renderizar sem servidor
6. Incorpore na página HTML do OAD

Exemplo de estrutura no repositório:

```
oad-equilibrio/
├── index.html
├── h5p/
│   ├── missao-1-cerrado/     # H5P extraído
│   ├── missao-2-caatinga/
│   └── boss-enem-pantanal/
└── js/h5p-standalone.min.js
```

---

## 🤖 6. H5P + IA Generativa

A IA acelera a **estruturação prévia** de conteúdos H5P — não substitui o(a) autor(a) pedagógico(a).

Use os templates prontos em [[Engenharia de Prompt para Educadores]] (seção 5) e a coletânea [[Prompts Exemplos]] (seção "Conteúdo interativo H5P") para:

- Estruturar roteiros de **Interactive Video** com timestamps e questões
- Gerar bancos de questões para **Quiz (Question Set)**
- Desenhar árvores de decisão de **Branching Scenario**
- Escrever feedback formativo em escala

⚠️ **Sempre revise cientificamente** o output antes de importar no editor H5P. Ver [[Uso Responsável de IA]] e [[Etica Pedagogica]].

---

## 📖 7. Exemplos de uso na comunidade

### Trilha Cinética Química — [bio-tech-edu.github.io/cinetica](https://bio-tech-edu.github.io/cinetica/)
- **Course Presentation** para narrativa de missões
- **Multiple Choice** para questões-desafio
- **Interactive Video** para revisão conceitual

### Trilha Equilíbrio Químico (2026)
- **Branching Scenario** — Missão 4 (Le Chatelier) com simulador de perturbações
- **Quiz** — Missão 5 (Boss ENEM) com questões oficiais 2013–2026
- **Image Hotspots** — Missão 3 (Amazônia) mostrando etapas do PCR

---

## 🚫 8. O que evitar

- ❌ Usar H5P como **substituto de bom design pedagógico** — a interatividade não conserta um plano de aula frágil
- ❌ **Excesso de gamificação** que compete com o conteúdo (pontuação piscando o tempo todo)
- ❌ **Feedback punitivo** ("Você perdeu!") — contraria nossa [[Etica Pedagogica]]
- ❌ **Ignorar acessibilidade** por assumir que "o H5P já cuida" — sempre teste!
- ❌ **Reter o `.h5p`** de forma proprietária — REA se compartilha
- ❌ Depender exclusivamente de conexão de alta velocidade — nosso público inclui escolas rurais

---

## 🔗 9. Recursos abertos e gratuitos

### Documentação oficial
- 🌐 [h5p.org](https://h5p.org) — site oficial (inglês)
- 📚 [Catálogo de tipos de conteúdo](https://h5p.org/content-types-and-applications)
- 🎓 [Tutoriais oficiais](https://h5p.org/documentation/for-authors/tutorials)

### Em português
- 🇧🇷 [Educare/Fiocruz — Moodle e H5P](https://educare.fiocruz.br/resource/show?id=bKErrQiE) — curso institucional gratuito
- 📄 [Moodle.com (PT-BR) — Como usar H5P](https://moodle.com/pt-br/noticia/como-usar-o-h5p-no-moodle/)
- 🎥 [YouTube — Atividades no Moodle: H5P](https://www.youtube.com/watch?v=e-B8h2gBM0k)

### Integração técnica
- 💻 [h5p-standalone (GitHub)](https://github.com/tunapanda/h5p-standalone) — renderizar H5P sem servidor
- 🔌 [Plugin H5P para WordPress](https://h5p.org/wordpress)
- 📦 [H5P para Moodle](https://h5p.org/moodle)

---

## 🧪 10. Checklist antes de publicar um H5P na comunidade

- [ ] Alinha-se a uma metodologia ativa (ver [[Metodologias Ativas]])
- [ ] Feedback formativo em todas as respostas (nunca punitivo)
- [ ] Tentativas ilimitadas configuradas
- [ ] Acessibilidade testada (alt-text, contraste, teclado)
- [ ] Paleta e tipografia da marca aplicadas (ver [[Identidade Visual]])
- [ ] Representatividade ancorada nas personagens (se aplicável)
- [ ] Licença aberta declarada (CC BY-SA 4.0 sugerida)
- [ ] Arquivo `.h5p` incluído no repositório em `/h5p/`
- [ ] Créditos e fontes científicas listados
- [ ] Uso de IA declarado, se houver (ver [[Uso Responsável de IA]])

---

<div align="center">

**🧩 H5P é ferramenta. Pedagogia crítica é o que transforma clique em aprendizado. 🌱💚**

</div>

➡️ **Veja também:** [[Engenharia de Prompt para Educadores]] · [[Prompts Exemplos]] · [[Metodologias Ativas]] · [[Etica Pedagogica]]
