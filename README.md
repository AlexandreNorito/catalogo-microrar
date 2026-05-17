# Catálogo Digital MicroRAR

Site estático do catálogo digital — pronto para deploy no Vercel, Netlify, Cloudflare Pages ou GitHub Pages.

## Estrutura

``` 
.
├── index.html          ← arquivo principal (catálogo)
├── favicon.svg         ← ícone da aba
├── og-image.jpg        ← preview de compartilhamento (1200×630)
├── sitemap.xml         ← mapa do site para buscadores
├── robots.txt          ← política de crawlers (inclui bots de IA)
├── llms.txt            ← resumo otimizado para engines de IA (GEO)
├── vercel.json         ← headers de cache + segurança
└── assets/             ← fontes Montserrat, logos, imagens, ícones
```

> Existe também um `Catalogo MicroRAR — standalone.html` (bundle único de 1.7 MB) — use só se precisar enviar por e-mail/WhatsApp. Para web, publique a versão modular (`index.html` + `assets/`), que carrega mais rápido por causa do cache.

## Antes de publicar — atualize o domínio

O catálogo está configurado para `https://catalogo-microrar.vercel.app/`. Se for usar outro domínio (ex: `microrar.vercel.app` ou `microrar.com.br/catalogo`), faça find-and-replace nos arquivos:

- `index.html` (meta canonical, OG, Twitter, JSON-LD)
- `sitemap.xml`
- `robots.txt`
- `llms.txt`

## Deploy no Vercel

### Opção A · via GitHub (recomendada)

1. Suba este diretório para um repositório GitHub
2. Em [vercel.com/new](https://vercel.com/new), importe o repositório
3. Framework Preset: **Other** (site estático)
4. Build Command: deixe em branco
5. Output Directory: deixe em branco (raiz)
6. Deploy

Cada `git push` redeploya automaticamente.

### Opção B · CLI

```bash
npm i -g vercel
vercel --prod
```

### Domínio próprio

No painel Vercel → Settings → Domains → adicione `catalogo-microrar.vercel.app` e siga as instruções de DNS (CNAME ou registros A).

## Após o deploy — checklist SEO

1. **Google Search Console** — adicione a propriedade e envie `sitemap.xml`
2. **Bing Webmaster Tools** — mesmo procedimento
3. **Validador de dados estruturados**: <https://search.google.com/test/rich-results>
4. **Preview Open Graph**: <https://opengraph.dev/>
5. **PageSpeed Insights**: <https://pagespeed.web.dev/>
6. **Schema validator**: <https://validator.schema.org/>

## O que está incluso de SEO

- ✅ `<title>`, `description`, `keywords`, `canonical`, `robots`
- ✅ Open Graph completo (Facebook, LinkedIn, WhatsApp)
- ✅ Twitter Card (`summary_large_image`)
- ✅ Geo meta tags (Brasil, pt-BR)
- ✅ JSON-LD: Organization, WebSite, WebPage, BreadcrumbList, ItemList de produtos
- ✅ Sitemap XML com imagens
- ✅ robots.txt permissivo para Google, Bing, GPTBot, ClaudeBot, PerplexityBot etc.
- ✅ llms.txt (GEO — resumo estruturado para LLMs)
- ✅ Headers de cache (1 ano para assets imutáveis)
- ✅ Headers de segurança (HSTS, X-Frame-Options, Referrer-Policy)
- ✅ Favicon SVG (escala em qualquer densidade)
- ✅ Preload das fontes principais (Montserrat Bold/Medium)
- ✅ Atributos `alt` em todas as imagens
- ✅ HTML semântico (`<section>`, `<h2>`, `<nav>`, `<aside>`)
- ✅ Estrutura responsiva (desktop, tablet, mobile)
