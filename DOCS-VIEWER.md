# 📚 Visualizador de Documentação Markdown

O site ApexPHP inclui um visualizador de documentação Markdown totalmente funcional!

## ✨ Características

- ✅ **Renderização Markdown** - Converte arquivos `.md` em HTML formatado
- ✅ **Syntax Highlighting** - Destaque de código com Highlight.js
- ✅ **Navegação por Sidebar** - Menu lateral com todos os documentos
- ✅ **Design Responsivo** - Funciona perfeitamente em mobile
- ✅ **URLs Amigáveis** - `docs.html?doc=README`
- ✅ **Estilo ApexPHP** - Cores laranja-amarelo do branding
- ✅ **Suporte a Tabelas** - Tabelas Markdown renderizadas
- ✅ **Blockquotes** - Citações estilizadas
- ✅ **Links Internos** - Navegação entre documentos

## 🚀 Como Usar

### Acessar a Documentação

1. **Página principal:**

   ```
   http://localhost:8000/site/docs.html
   ```

2. **Documento específico:**
   ```
   http://localhost:8000/site/docs.html?doc=QUICKSTART
   http://localhost:8000/site/docs.html?doc=API-GUIDE
   http://localhost:8000/site/docs.html?doc=01-MODELS
   ```

### Adicionar Novo Documento

Edite o arquivo `site/docs.html` e adicione um novo item na sidebar:

```html
<li>
  <a href="#" class="doc-link" data-file="/SEU-ARQUIVO.md">
    <i class="fas fa-file"></i> Seu Título
  </a>
</li>
```

## 📖 Documentos Disponíveis

### Guias Principais

- README.md - Introdução ao framework
- QUICKSTART.md - Início rápido
- INSTALL.md - Instalação
- API-GUIDE.md - Guia de API REST
- CRUD-GENERATOR.md - Gerador de CRUD
- ROUTES.md - Sistema de rotas
- VALIDATION.md - Validação de dados
- ATTRIBUTES-GUIDE.md - PHP Attributes
- SWAGGER-GUIDE.md - Documentação Swagger

### Guias Detalhados (docs/)

- 00-INTRODUCTION.md - Introdução detalhada
- 01-MODELS.md - Eloquent Models
- 02-CONTROLLERS.md - Controllers
- 03-VIEWS.md - Blade Views
- 04-AUTHENTICATION.md - Autenticação
- 05-MIGRATIONS.md - Database Migrations
- 06-PAGINATION.md - Paginação
- 07-CONSOLE.md - Comandos CLI
- 08-API.md - API REST
- ROADMAP.md - Roadmap do projeto

## 🎨 Tecnologias Utilizadas

- **Marked.js** - Parser Markdown para JavaScript
- **Highlight.js** - Syntax highlighting de código
- **Font Awesome** - Ícones
- **Inter & JetBrains Mono** - Fontes

## 🔧 Personalização

### Mudar Tema de Código

Edite a tag `<link>` do Highlight.js em `docs.html`:

```html
<!-- Trocar atom-one-dark por outro tema -->
<link
  rel="stylesheet"
  href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/github-dark.min.css"
/>
```

Temas disponíveis: https://highlightjs.org/examples

### Ajustar Cores

Edite as variáveis CSS em `docs.html`:

```css
:root {
  --primary: #ff8c00;
  --primary-dark: #ff6b00;
  --secondary: #ffd700;
}
```

## 📱 Responsividade

O visualizador é totalmente responsivo:

- **Desktop:** Sidebar fixa + conteúdo
- **Tablet:** Layout adaptado
- **Mobile:** Sidebar acima do conteúdo

## ⚡ Performance

- **Cache do Browser** - Arquivos JS/CSS cacheados
- **Lazy Loading** - Documentos carregados sob demanda
- **Code Splitting** - Highlight.js carrega apenas quando necessário

## 🔗 Integração com Site

Todos os links no `index.html` foram atualizados para apontar para `docs.html`:

```html
<!-- Antes -->
<a href="/docs/README.md">Documentação</a>

<!-- Depois -->
<a href="docs.html">Documentação</a>
```

## 📝 Formato Markdown Suportado

- [x] Headers (H1-H6)
- [x] Listas ordenadas e não ordenadas
- [x] Código inline e blocos
- [x] Links
- [x] Imagens
- [x] Tabelas
- [x] Blockquotes
- [x] Linha horizontal
- [x] Negrito e itálico
- [x] Task lists
- [x] GitHub Flavored Markdown (GFM)

## 🎯 Exemplo de Uso

```javascript
// Carregar documento programaticamente
loadMarkdown("/docs/QUICKSTART.md");

// Navegar para documento específico
window.location.href = "docs.html?doc=API-GUIDE";
```

## 🐛 Troubleshooting

**Problema:** Arquivo não carrega

- Verifique se o caminho em `data-file` está correto
- Certifique-se que o arquivo `.md` existe

**Problema:** Código não tem syntax highlighting

- Especifique a linguagem no bloco de código:
  ````markdown
  ```php
  <?php
  echo "Hello World";
  ```
  ````

**Problema:** Estilos não aparecem

- Verifique conexão com internet (CDNs)
- Inspecione console do browser

## 🚀 Melhorias Futuras

- [ ] Busca na documentação
- [ ] Índice automático (TOC)
- [ ] Modo escuro/claro
- [ ] Impressão otimizada
- [ ] Compartilhamento de seções
- [ ] Histórico de navegação

---

**Feito com ❤️ para ApexPHP Framework**
