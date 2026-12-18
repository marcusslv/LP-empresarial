# marcusslv.dev

Site profissional de Marcus Silva, Engenheiro de Software: serviços de arquitetura, desenvolvimento full stack,
integrações e consultoria técnica, com casos, trajetória e currículo.

Publicado em **https://www.marcusslv.dev/** pela Vercel, a cada push na branch `main`.

## Estrutura

```
LP-empresarial/
├── index.html                  # A página (única)
├── favicon.ico                 # Ficam na raiz porque navegadores e buscadores procuram aí
├── apple-touch-icon.png
├── robots.txt
├── sitemap.xml
├── assets/                     # Tudo o que o site serve
│   ├── css/styles.css          # CSS gerado pelo build (não editar à mão)
│   ├── img/                    # logo (WebP em 640 e 1280 px), foto (WebP), imagem de compartilhamento (og.jpg) e favicon.png
│   └── docs/curriculo-marcus-silva.pdf
├── src/css/main.css            # Fonte do CSS: estilos próprios + diretivas do Tailwind
├── tailwind.config.js          # Configuração do build
└── README.md
```

## Seções da página

| Âncora | Seção |
|---|---|
| (topo) | Hero com proposta, números e foto |
| — | Diagnóstico: problemas que resolvo |
| `#servicos` | Serviços |
| — | Como eu trabalho |
| `#stack` | Stack tecnológica |
| `#resultados` | Resultados em números |
| `#casos` | Casos (anonimizados) |
| `#sobre` | Sobre |
| `#trajetoria` | Trajetória e link para o currículo em PDF |
| `#contato` | E-mail, LinkedIn, WhatsApp, GitHub e currículo |

## Tecnologias

- HTML estático, sem framework nem JavaScript próprio.
- [Tailwind CSS 3.4](https://v3.tailwindcss.com/) compilado para `assets/css/styles.css`, só com as classes usadas.
- Vercel Web Analytics.

## Editar

- **Textos e seções:** direto no `index.html`.
- **Cores e estilos próprios** (`.card`, `.btn-primary`, `.section-kicker` etc.): em `src/css/main.css`. As cores
  ficam nas variáveis do `:root`.
- **Depois de qualquer mudança de CSS ou de classe do Tailwind no HTML, gere o CSS de novo:**

```bash
npx tailwindcss@3.4.17 -c tailwind.config.js -i src/css/main.css -o assets/css/styles.css --minify
```

Sem esse passo, a classe nova não tem efeito no site. O `styles.css` gerado vai no commit, porque a Vercel publica os
arquivos como estão, sem build.

Em `src/css/main.css`, o CSS próprio vem antes das diretivas `@tailwind`: onde as regras se cruzam (por exemplo,
`.container`), vale a do Tailwind.

## Rodar localmente

```bash
python3 -m http.server 8000
```

Abra http://localhost:8000. Os caminhos começam com `/`, então abrir o `index.html` direto pelo navegador quebra as
imagens e o CSS.

## SEO e compartilhamento

- `<head>` com `description`, `canonical`, Open Graph (`assets/img/og.jpg`, 1200×630), Twitter Card e JSON-LD
  `Person` ligando o site ao LinkedIn e ao GitHub.
- `robots.txt` e `sitemap.xml` na raiz. Ao mudar a página, atualize o `<lastmod>` do sitemap.
- Para atualizar o cartão do link no LinkedIn depois de mudar título, descrição ou imagem, rode o
  [Post Inspector](https://www.linkedin.com/post-inspector/) com `https://www.marcusslv.dev/`.

## Conferir antes de publicar

- [PageSpeed Insights](https://pagespeed.web.dev/): em 18/12/2026, celular com 95 de desempenho, 95 de acessibilidade
  (antes da correção de contraste), 100 de práticas recomendadas e 100 de SEO.
- Largura de celular (375 px) sem rolagem horizontal.
