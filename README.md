# 📚 Wiki da Comunidade Bio+Tech EduDesign — Pacote Local

> Este pacote contém **todos os arquivos Markdown** da Wiki oficial da organização [Bio-Tech-Edu](https://github.com/Bio-Tech-Edu), prontos para serem enviados ao repositório da Wiki no GitHub.

---

## 📦 Conteúdo do pacote

### 🏠 Estrutura de navegação
- `Home.md` — Página inicial da Wiki
- `_Sidebar.md` — Menu lateral fixo
- `_Footer.md` — Rodapé fixo

### 🚀 Onboarding
- `Primeiros-Passos.md`
- `Tutorial-GitHub-Iniciantes.md`

### 📚 Pedagogia e Conteúdo
- `Metodologias-Ativas.md`
- `Padrões-de-Conteúdo-Educacional.md`
- `Etica-Pedagogica.md`

### 🎨 Design e Acessibilidade
- `Identidade-Visual.md`
- `Guia-de-Acessibilidade.md`

### 💻 Técnico
- `Guia-Técnico.md`

### 🤖 IA e Interatividade
- `Uso-Responsavel-de-IA.md`
- `Engenharia-de-Prompt-para-Educadores.md` — inclui seção **H5P + IA**
- `Prompts-Exemplos.md` — coletânea por disciplina e finalidade
- `H5P.md` — guia completo de conteúdo interativo

### 🏛️ Comunidade
- `Como-Decidimos.md`
- `Badges-e-XP.md`
- `Roadmap.md`
- `FAQ.md`

---

## 🚀 Como publicar no GitHub Wiki

### Opção A — Via interface web (mais simples)

1. Ative a Wiki no repositório `Bio-Tech-Edu/.github` (Settings → Features → Wikis)
2. Crie a primeira página **Home** pela interface
3. Para cada arquivo `.md` deste pacote:
   - Clique em **New Page** no GitHub Wiki
   - Cole o conteúdo do arquivo
   - Use o **nome do arquivo sem `.md`** como título (o GitHub converte hífens em espaços)

### Opção B — Via Git (recomendado para publicar tudo de uma vez)

```bash
# 1. Clone o repositório da Wiki (após ativar a Wiki e criar a Home)
git clone https://github.com/Bio-Tech-Edu/.github.wiki.git
cd .github.wiki

# 2. Copie todos os arquivos deste pacote para dentro
cp /caminho/para/biotech-wiki/*.md .

# 3. Commit e push
git add .
git commit -m "docs: publica wiki completa da comunidade"
git push origin master
```

---

## 🔗 Convenções

- Links internos entre páginas usam o formato `[[Nome da Página]]` (nativo do GitHub Wiki)
- Arquivos com acentos/hífens no nome são resolvidos automaticamente pelo GitHub Wiki
- Imagens usam URLs absolutas do repositório `.github/profile/`

---

## 📄 Licença

Todos os arquivos são publicados sob a mesma licença do repositório `.github` da organização:
- **Conteúdo:** CC BY-SA 4.0
- **Código de exemplo:** MIT

---

<div align="center">

**🌱 Wiki mantida coletivamente pela comunidade Bio+Tech EduDesign. 💚**

</div>
