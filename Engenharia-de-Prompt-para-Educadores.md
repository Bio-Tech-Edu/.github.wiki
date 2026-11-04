# 🤖 Engenharia de Prompt para Educadores(as)

> Um guia prático, ético e pedagogicamente fundamentado para conversar melhor com ferramentas de IA generativa — pensado para quem ensina.

<div align="center">
<img src="https://github.com/Bio-Tech-Edu/.github/raw/main/profile/hero.png" width="70%">
</div>

---

## 🌱 Por que educadores(as) precisam saber isso?

A IA generativa (ChatGPT, Gemini, Claude, Copilot etc.) já faz parte do cotidiano de milhões de estudantes brasileiros. Ignorar essa realidade é abrir mão do papel formativo. Mas **usar IA como educador(a) exige competências específicas**:

- Saber **formular pedidos claros** (prompts) para obter respostas úteis
- Saber **avaliar criticamente** o que a IA produz
- Saber **ensinar estudantes** a fazer o mesmo com autonomia
- Saber **onde a IA não deve substituir** o julgamento pedagógico humano

📖 *Inspirado em:* [ITS Rio — Engenharia de Prompt: IA e Ferramentas para Educação e Pesquisa](https://itsrio.org/pt/cursos/engenharia-de-prompt-ia-ferramentas-para-educacao-e-pesquisa/) e nas orientações da UNESCO (2024) para uso de IA generativa na educação.

---

## 🧭 1. O que é Engenharia de Prompt?

**Engenharia de Prompt** é a disciplina que estuda como formular instruções (prompts) para modelos de linguagem gerarem respostas mais úteis, precisas e adequadas ao contexto.

Um bom prompt tem, em geral, **5 componentes**:

| Componente | Pergunta que responde | Exemplo |
|:---|:---|:---|
| 🎭 **Papel** | Quem a IA deve ser? | *"Você é uma professora de Química do Ensino Médio…"* |
| 🎯 **Tarefa** | O que fazer? | *"…crie uma sequência didática de 4 aulas…"* |
| 📚 **Contexto** | Sobre o quê? Para quem? | *"…sobre equilíbrio químico, para 3ª série do EM…"* |
| 📐 **Formato** | Como entregar? | *"…em Markdown, com objetivos BNCC e rúbrica de avaliação…"* |
| ⚠️ **Restrições** | O que evitar/incluir? | *"…contextualizada em biomas brasileiros, com representatividade feminina na ciência."* |

---

## 🎓 2. Princípios de bom prompt (para educação)

### 2.1 Seja específico
❌ *"Faça uma aula sobre equilíbrio químico"*
✅ *"Elabore um plano de aula de 50 min sobre equilíbrio químico dinâmico para 3ª série do EM, com um problema-âncora do cotidiano, três atividades em grupo e uma rúbrica de avaliação formativa."*

### 2.2 Dê contexto de público
Informe **quem** vai aprender: nível escolar, faixa etária, contexto socioeconômico, pré-requisitos, tempo disponível.

### 2.3 Peça formato estruturado
Modelos respondem melhor quando você diz **como** quer a resposta: tabela, lista, JSON, Markdown, código, número de palavras, arquivo H5P.

### 2.4 Itere (não desista no primeiro resultado)
O primeiro output raramente é o melhor. Refine: *"Reformule mais acessível", "Adicione fontes", "Traga um exemplo do Cerrado"*.

### 2.5 Peça fontes e sinalize limitações
✅ *"Cite as fontes usadas. Se algum dado não tiver fonte confiável, sinalize com [não verificado]."*

### 2.6 Alinhe com pedagogia crítica
Ancore o prompt em **metodologias e valores** que você defende — ABP, gamificação, representatividade, acessibilidade.

### 2.7 Nunca terceirize o julgamento pedagógico
IA é **rascunho e apoio**. A curadoria final é sua. Ver [[Etica-Pedagogica]].

---

## 🧪 3. Estruturas prontas (templates)

### 3.1 Template: Plano de aula

```
Você é [papel: professor(a) de X, especialista em Y].
Elabore um plano de aula de [duração] sobre [tema] para [público-alvo].

Contexto:
- Nível de ensino: [ex.: 3ª série EM]
- Pré-requisitos: [ex.: reações reversíveis]
- Realidade da turma: [ex.: escola pública, baixa conectividade]

Metodologias: [ex.: ABP + gamificação]
Habilidades BNCC/ENEM: [ex.: EM13CNT101, H17]

Formato de entrega:
- Markdown
- Seções: Objetivos, Habilidades, Sequência didática, Recursos, Avaliação
- Rúbrica com 4 níveis de desempenho

Restrições:
- Contextualize com [ex.: biomas brasileiros]
- Cite ao menos 2 cientistas [ex.: brasileiras]
- Nada de linguagem capacitista ou estereótipos
```

### 3.2 Template: Feedback formativo em atividade

```
Aja como um(a) tutor(a) formativo(a).
Considere que a estudante respondeu: "[resposta]"
A resposta correta é: "[gabarito]"

Elabore um feedback que:
- Reconheça o que houve de correto (se houver)
- Explique o conceito envolvido em linguagem acolhedora
- Sugira um caminho concreto para retomar
- Nunca use termos punitivos ("errado", "falhou")
- Termine com um convite à nova tentativa
```

### 3.3 Template: Adaptar conteúdo para acessibilidade

```
Reescreva o texto abaixo aplicando princípios de acessibilidade textual:
- Frases curtas (máx. 20 palavras)
- Voz ativa
- Sem jargão sem explicação
- Alt-text descritivo para cada imagem citada
- Nível de leitura: Ensino Médio (rede pública)

Texto original: [colar aqui]
```

### 3.4 Template: Gerar uma imagem/ infográfico com finalidade pedagógica:

Para IA gerar uma imagem é necessário have certo detalhamento a mais do que na produção textual, o que significca que melhor será o resultado produzido ou mais próximo do atender ao seu objetivo. Nesse sentido, é importante ter os seguintes componentes no prompt de geração de imagem ou infográfico:

* [SUJEITO E AÇÃO CENTRAL]: Descreva quem está na imagem e o que está fazendo. Priorize termos concretos.

* [AMBIENTE E DETALHES DE FUNDO]: Contextualize o espaço, preferindo fundos levemente desfocados para manter o foco no sujeito.

* [ESTILO VISUAL E CÂMERA]:  Define o acabamento realista e corporativo, afastando a imagem de texturas "artificiais" de IA.

* [PALETA DE CORES E ILUMINAÇÃO]: Direciona a estética e a identidade visual.

* [PROPRIEDADES DA EDTECH / BRANDING]:  Elementos que reforçam a narrativa de educação e tecnologia humanizada.

* `--ar 16:9`:  Parâmetro de proporção (aspect ratio) ideal para imagens de destaque (banners/hero images) em posts de blog. Se estiver usando o DALL-E 3 (via ChatGPT), substitua por uma instrução em texto no início: "Uma imagem horizontal na proporção 16:9..."


|Formato e Parâmetro | Uso Educacional e Corporativo | Foco Visual | Adaptação para DALL-E 3 (ChatGPT)|
| -- | -- | -- | -- |
|🖥️ Paisagem (Widescreen)--ar 16:9 | Banners/hero images de blogs, slides de apresentação (PowerPoint, Google Slides, Canva), interfaces de AVAs e videoaulas no YouTube. | Cenários amplos, salas de aula híbridas, linhas do tempo horizontais ou infográficos de comparação lado a lado. | Descreva em linguagem natural no início do prompt: "Uma imagem widescreen horizontal na proporção de aspecto 16:9 mostrando..." ou selecione "Widescreen" na interface.|
|📄 Retrato (Vertical)--ar 4:5 ou --ar 2:3 | Infográficos em tópicos, fluxogramas verticais, guias passo a passo para PDF/impressão e carrosséis educacionais no Instagram/LinkedIn. | Leitura de dados de cima para baixo e destaque do corpo inteiro de um personagem ou sujeito pedagógico. | Use comandos textuais como: "Uma imagem vertical no formato retrato (proporção 4:5)..." ou "Um infográfico vertical longo...".|
|📱 Vertical Longo (Mobile)--ar 9:16 | Pílulas de conhecimento e microlearning para Instagram Stories, TikTok, YouTube Shorts ou comunidades no WhatsApp/Telegram. | Forte impacto rápido com pouco texto centralizado, focado no engajamento imediato e na leitura ágil na tela do celular. | Insira no início: "Uma imagem vertical para celular na proporção 9:16...".|
|🔲 Quadrado (Square)--ar 1:1 | Avatares de perfis, ícones de módulos em aplicativos, ilustrações conceituais inseridas no texto do blog e posts de feed. | Centralização total da atenção no objeto principal (selos, livros, objetos 3D), eliminando distrações periféricas. | É o formato padrão. Caso precise reforçar, use: "Uma imagem quadrada na proporção 1:1...".|


```
Gere uma imagem contendo essas características:
[SUJEITO E AÇÃO CENTRAL]:
Uma professora negra de 35 anos apontando com entusiasmo para uma tela digital;
[AMBIENTE E DETALHES DE FUNDO]:
Ao fundo, uma sala de aula de tecnologia híbrida e colaborativa refletida por um espelho lateral;
[ESTILO VISUAL E CÂMERA]: 
Fotografia comercial autêntica, estilo editorial educacional, foto tirada com lente de 50mm, profundidade de campo rasa, foco nítido no sujeito, alta resolução;
[PALETA DE CORES E ILUMINAÇÃO]:
Iluminação natural suave vinda de uma janela lateral, tons quentes e acolhedores, paleta de cores equilibrada com tons azuis e brancos;
[PROPRIEDADES DA EDTECH / BRANDING]:
Atmosfera inspiradora, tecnológica, amigável e acessível. Sem elementos futuristas exagerados ou robôs.
--ar 16:9

Na sequência traga uma frase descritiva para acessibilidade digital [Alt-text descritivo para cada imagem gerada]
- Frases curtas (máx. 20 palavras);
- Voz ativa;
- Sem jargão, sem explicação exagerada;
- Nível de leitura do público alvo: Ensino Médio (rede pública).

```

---

## 💡 4. Exemplo real da comunidade — Trilha de Equilíbrio Químico

O prompt abaixo foi utilizado na produção da trilha **Equilíbrio Químico** do Pré-ENEM Digital MT, e ilustra vários princípios deste guia:

````markdown
Considerando a perspectiva de organização da aula de química no curso preparatório
ao ENEM, tendo como tema central "Equilíbrio químico", conforme essa vídeo aula:
https://www.youtube.com/watch?v=D0LuUoLGldQ
e os anexos dessa instrução [imagens da apostila referente ao conteúdo e um arquivo
modelo conceitual gerado por IA anteriormente].

Gere uma aula interativa e dinâmica em formato HTML, aplicando as metodologias
ativas: aprendizagem baseada em problema e gamificação
(exemplo - https://bio-tech-edu.github.io/cinetica/).

Crie as imagens dos avatares descritos no modelo conceitual em anexo, como por
exemplo o arquivo anexado denominado "nise.png". Colocando como desafios as
questões da apostila conforme a imagem em anexo, e acrescentando outras ao
estilo do ENEM.
````

### 🔍 Anatomia do prompt (por que ele funciona)

| Componente | O que o prompt faz | Por que é uma boa prática |
|:---|:---|:---|
| 🎭 **Papel implícito** | Assume produção pedagógica de curso preparatório ENEM | Situa a IA no domínio correto |
| 🎯 **Tarefa clara** | "Gere uma aula interativa em HTML" | Formato de saída definido |
| 📚 **Contexto multimodal** | Referencia vídeo-aula, apostila (imagens) e modelo conceitual anterior | Ancoragem em fontes reais evita "invenção" |
| 📐 **Metodologia explícita** | Nomeia ABP e gamificação | Alinha com pedagogia da comunidade |
| 🔗 **Exemplo de referência** | Link para OAD anterior (Cinética) | IA replica padrão estético e narrativo já validado |
| 👥 **Representatividade** | Solicita avatares de cientistas nomeadas (ex.: "nise.png" — Nise da Silveira) | Aplica princípio ético de representatividade **ancorada** |
| 📝 **Fontes de conteúdo** | Questões da apostila + questões estilo ENEM | Curadoria pedagógica + prática avaliativa autêntica |

### ✏️ Como você pode adaptar

Substitua os campos entre colchetes para outros temas:

- `[Equilíbrio químico]` → `[Termoquímica]`, `[Cinética]`, `[Fotossíntese]`
- `[vídeo-aula]` → outra referência audiovisual confiável
- `[apostila]` → material didático de sua escola
- `[avatares de cientistas]` → outras figuras representativas do campo

---

## 🧩 5. Prompts para gerar conteúdo interativo H5P

O **H5P** ([h5p.org](https://h5p.org)) é um padrão aberto para conteúdo interativo (quizzes, vídeos interativos, hotspots, apresentações ramificadas). A IA generativa pode acelerar a **estruturação prévia** do conteúdo H5P, mesmo sem gerar o `.h5p` diretamente. Ver o guia completo em [[H5P]].

### 5.1 Template: Estruturar um Interactive Video H5P

```
Você é uma designer instrucional especialista em H5P.
Preciso estruturar um "Interactive Video" H5P a partir do vídeo:
[URL ou tema do vídeo]

Para cada momento pedagogicamente relevante do vídeo, gere:
- Timestamp aproximado (mm:ss)
- Tipo de interação H5P sugerido (Multiple Choice, Fill in the Blanks,
  True/False, Mark the Words, Summary)
- Enunciado da questão
- Alternativas (quando aplicável)
- Resposta correta
- Feedback formativo (acolhedor, com dica de retomada)

Tema pedagógico: [ex.: Equilíbrio Químico / Le Chatelier]
Público-alvo: [ex.: 3ª série EM / Pré-ENEM]
Metodologias: [ex.: ABP + gamificação]

Formato de saída: tabela Markdown pronta para importar como roteiro H5P.
```

### 5.2 Template: Course Presentation H5P gamificada

```
Estruture uma "Course Presentation" H5P sobre [tema] com:
- 8 a 12 slides sequenciais
- 1 slide-problema inicial (ABP)
- Slides de conteúdo com hotspots interativos
- 3 slides de desafio com Multiple Choice ou Drag and Drop
- 1 slide-boss ENEM ao final
- Feedback formativo em todas as respostas
- Barra de progresso e sistema de XP

Público: [ex.: EM 3ª série]
Referências científicas obrigatórias: [ex.: SBQ, Atkins 2018]

Entregue como tabela: | Slide # | Título | Tipo H5P | Conteúdo | Interação | Feedback |
```

### 5.3 Template: Branching Scenario H5P (dilema ético/científico)

```
Crie um "Branching Scenario" H5P com dilema científico sobre [tema].

Contexto narrativo: [ex.: uma cientista precisa decidir como tratar amostras
de água pantaneira contaminada].

Estrutura:
- 1 cena inicial de contextualização
- 3 pontos de decisão com 2-3 caminhos cada
- Feedback formativo em cada caminho (não punitivo)
- Convergência em 1 desfecho reflexivo
- Referências científicas para aprofundamento

Formato: fluxograma textual + roteiro de cada cena em Markdown.
```

### 🔗 Prompts H5P + trilha didática

Ao integrar H5P com nossos OADs (Cinética, Equilíbrio etc.), peça sempre:

> *"Mantenha coerência estética e narrativa com o OAD [exemplo-url]. Use as mesmas mentoras/personagens. Aplique a paleta Bio+Tech EduDesign (turquesa #5BC8C8, azul petróleo #1B3A5C). Garanta acessibilidade WCAG AA."*

---

## 🚫 6. O que evitar (más práticas)

| ❌ Má prática | Por quê? |
|:---|:---|
| *"Faça uma prova"* | Sem contexto, sem público, sem conteúdo — output será genérico |
| Pedir que a IA "invente" fontes | Modelos podem alucinar referências que não existem |
| Compartilhar dados de estudantes com IA pública | Viola LGPD e nossa [Política de Segurança](https://github.com/Bio-Tech-Edu/.github/blob/main/SECURITY.md) |
| Copiar output da IA sem revisão | Risco de erro científico, viés, plágio |
| Usar IA para "fechar nota" de estudante | Avaliação de aprendizagem exige julgamento humano |
| Prompts que reforçam estereótipos | *"Como uma menina explicaria…"* → viés incorporado no output |

---

## 🧬 7. Ética e uso responsável

Este guia se conecta diretamente com:

- 📜 [CODE_OF_CONDUCT.md — Seção IA Responsável](https://github.com/Bio-Tech-Edu/.github/blob/main/CODE_OF_CONDUCT.md#-uso-responsável-de-inteligência-artificial)
- 🤖 [[Uso Responsavel de IA]]
- 📚 [[Etica Pedagogica]]

### Princípios da UNESCO (2024) que se aplicam:
1. **Abordagem humanística** — IA serve à formação humana
2. **Transparência** — declare quando e como usou IA
3. **Não maleficência** — nenhum output publicado sem revisão
4. **Formação crítica** — ensine estudantes a questionar a IA, não a idolatrá-la

---

## 📚 8. Recursos gratuitos e abertos para aprofundar

### 📖 Guias e e-books gratuitos em português

| Recurso | Fonte | Foco |
|:---|:---|:---|
| [Guia de Engenharia de Prompt (PT)](https://www.promptingguide.ai/pt) | promptingguide.ai | Completo, técnico e didático |
| [Guia de Prompts de IA para Professores](https://www.edocente.com.br/conteudos/guia-de-prompts-de-ia-para-professores/) | Editora do Docente | Foco em educação básica |
| [Guia prático de prompt para servidores públicos](https://www.gov.br/governodigital/pt-br/infraestrutura-nacional-de-dados/inteligencia-artificial-1/publicacoes/guia-pratico-de-prompt-e-pesquisa-com-ia-para-servidores-publicos) | Gov.br | Aplicações públicas |
| [Guia de Engenharia de Comando — Google Cloud (PT)](https://cloud.google.com/discover/what-is-prompt-engineering?hl=pt-BR) | Google | Fundamentos técnicos |

### 🎥 Cursos gratuitos

| Curso | Instituição | Formato |
|:---|:---|:---|
| [Engenharia de Prompt: IA e Ferramentas para Educação e Pesquisa](https://itsrio.org/pt/cursos/engenharia-de-prompt-ia-ferramentas-para-educacao-e-pesquisa/) | ITS Rio | Online, focado em educação/pesquisa |
| [Learn Prompting](https://learnprompting.org) | Comunidade | Trilha completa e gratuita |
| [Elements of AI (PT)](https://www.elementsofai.com/pt) | U. de Helsinki | Certificado gratuito |

### 📄 Documentos institucionais

- UNESCO. [*Guia para a IA generativa na educação e na pesquisa*](https://unesdoc.unesco.org/ark:/48223/pf0000390241). 2024.
- UNESCO. [*Recomendação sobre a Ética da IA*](https://unesdoc.unesco.org/ark:/48223/pf0000381137_por). 2021.

---

## 🧭 9. Checklist antes de usar output de IA em sala

- [ ] O conteúdo científico está correto? Verifiquei em fonte primária?
- [ ] Há vieses (gênero, raça, classe) no texto ou imagem?
- [ ] A linguagem é adequada ao meu público?
- [ ] O material respeita acessibilidade (alt-text, contraste, clareza)?
- [ ] Vou **declarar** aos estudantes o uso de IA na produção?
- [ ] Estou usando IA para **ampliar** meu trabalho, não para substituir meu julgamento?
- [ ] Nenhum dado sensível de estudante foi enviado a uma IA pública?

---

➡️ **Veja também:** [[Prompts-Exemplos]] · [[H5P]] · [[Etica-Pedagogica]]

<div align="center">

**🤖 A IA é um instrumento poderoso. Educadora(o) crítica(o) é quem afina o instrumento. 🌱💚**

</div>
