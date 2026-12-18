# Marcus Silva | Engenharia de Software

Landing page empresarial apresentando serviços de arquitetura de software, desenvolvimento full stack e consultoria técnica.

## 🎯 Sobre

Site profissional que apresenta a expertise em:
- **Arquitetura de Software** - Design escalável e sustentável
- **Desenvolvimento Full Stack** - Soluções completas e integradas
- **APIs e Integrações** - Comunicação entre sistemas
- **Consultoria Técnica** - Orientação estratégica para produtos digitais

## ✨ Características

- **Design Moderno**: Interface dark mode elegante e profissional
- **Responsivo**: Totalmente adaptável para dispositivos móveis
- **Performance**: Carregamento rápido com CSS otimizado
- **Acessibilidade**: Navegação clara e intuitiva
- **SEO Otimizado**: Meta tags descritivas e estrutura semântica

## 🏗️ Estrutura

```
LP-empresarial/
├── index.html            # Página: HTML, CSS próprio e script do contato
├── styles.css            # CSS do Tailwind gerado (não editar à mão)
├── tailwind.config.js    # Configuração do build do CSS
├── tailwind.input.css    # Entrada do build do CSS
├── logo.png, foto-marcus-silva.jpg, og.jpg, favicon.*, apple-touch-icon.png
├── curriculo-marcus-silva.pdf
├── robots.txt, sitemap.xml
└── README.md             # Este arquivo
```

### Seções do Site

1. **Header** - Navegação e branding
2. **Hero Section** - Apresentação principal com CTA
3. **Serviços** - Card com principais ofertas
4. **Stack Tecnológico** - Tecnologias utilizadas
5. **Resultados** - Casos de sucesso e métricas
6. **Sobre** - Apresentação pessoal
7. **Contato** - Formulário de comunicação
8. **Footer** - Links e informações adicionais

## 🛠️ Tecnologias

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização avançada com variáveis CSS
- **Tailwind CSS 3.4** - Framework utilitário, com o CSS gerado em `styles.css` (sem o CDN, que não é para produção)
- **JavaScript** - Interatividade (scroll suave)

## 🎨 Paleta de Cores

| Elemento | Cor |
|----------|-----|
| Background | #0B0B0B |
| Surface | #151515 |
| Text | #F5F5F5 |
| Muted | #B0B0B0 |
| Border | #292929 |

## 📱 Responsividade

O site é totalmente responsivo com breakpoints:
- **Desktop**: Versão completa com navegação horizontal
- **Mobile** (< 768px): Menu reduzido, layout otimizado

## 🚀 Como Usar

1. Abra o arquivo `index.html` em um navegador web
2. Navegue pelas seções usando o menu ou scroll
3. Utilize os botões de CTA para chamar à ação
4. Preencha o formulário de contato para enviar mensagens

## 🎨 Build do CSS

O `styles.css` contém só as classes do Tailwind usadas no `index.html`. **Depois de acrescentar ou trocar classes do
Tailwind no HTML, gere o CSS de novo**, senão a classe nova não tem efeito:

```bash
npx tailwindcss@3.4.17 -c tailwind.config.js -i tailwind.input.css -o styles.css --minify
```

O CSS próprio (variáveis, `.card`, `.btn-primary` etc.) continua no `<style>` do `index.html` e não precisa de build.

## 💻 Customizações Possíveis

- Editar as seções de conteúdo diretamente no HTML
- Ajustar cores alterando as variáveis CSS no `:root`
- Modificar espaçamento e layout com classes Tailwind
- Integrar formulário de contato com backend

## 📧 Contato

Para mais informações, visite as redes sociais ou preencha o formulário de contato no site.

---

**Desenvolvido com ❤️ para empresas e produtos digitais**
