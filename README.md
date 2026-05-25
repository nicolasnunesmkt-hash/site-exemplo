# Site Estúdio Vértice (exemplo)

Site institucional minimalista de **uma página (one-pager)** + blog com painel próprio de publicação. Stack: **Astro 5 + Markdown + Vercel** (custo R$ 0/mês).

> Este é um **site de exemplo** usado em aula. Marca, textos e contatos são fictícios — troque por dados reais antes de publicar de verdade.

## Estrutura (páginas)

```
/             → Home one-pager (Hero · Sobre · Serviços · Como trabalhamos · Frase · Contato)
/blog         → Listagem de posts
/blog/[slug]  → Post individual
/admin        → Painel próprio para publicar posts pela web
```

URLs antigas (`/sobre`, `/servicos`, `/contato`) viram **redirects 301** para anchors da Home, configurados em `vercel.json`.

## Estrutura de arquivos

```
src/
├── components/        → Header, Footer
├── content/blog/      → posts em Markdown (vazio por padrão)
├── content.config.ts  → Schema dos posts
├── layouts/           → BaseLayout (SEO, OpenGraph, Schema.org)
├── lib/               → auth, contacts, github, store
├── pages/
│   ├── index.astro    → Home one-pager
│   ├── admin/         → Painel de publicação
│   ├── api/           → Rotas do painel (login, posts, etc.)
│   └── blog/          → Listagem + post individual
└── styles/global.css  → Tokens de marca

public/
├── favicon.svg
├── logo-completo-horizontal.svg
├── logo-completo-vertical.svg
├── logo-completo-inline.svg
├── logo-icone.svg
└── logo-icone-transparent.svg

vercel.json    → redirects 301
.env           → credenciais do painel (NÃO versionar)
```

## Comandos

```bash
npm install       # primeira vez
npm run dev       # dev server local (http://localhost:4321)
npm run build     # build estático em ./dist
npm run preview   # serve o build local
```

## Deploy

1. Subir o conteúdo deste diretório para um repositório GitHub próprio
2. Criar conta gratuita em [vercel.com](https://vercel.com) e conectar com o GitHub
3. Importar o repositório — o Vercel detecta Astro automaticamente e roda o build
4. Apontar o domínio (ex: `estudiovertice.com.br`) para a Vercel (instruções no painel)
5. SSL automático, deploy a cada push na branch `main`

Custo: R$ 0/mês (Vercel Hobby plan + GitHub free).

## Painel de publicação (/admin)

Acesse `{dominio}/admin`, faça login com as credenciais do `.env` e publique posts pela interface web. O painel commita o `.md` no repositório via API do GitHub; o Vercel detecta o push e rebuilda.

**Variáveis de ambiente** (ver `.env.example`): `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `SESSION_SECRET` e as `GITHUB_*` para o backend de publicação.

## Tokens de marca (referência rápida)

| Token | Valor | Uso |
|-------|-------|-----|
| `--primary` | `#0B1120` | Charcoal — texto, headings, fundos escuros |
| `--secondary` | `#F59E0B` | Âmbar — destaques, CTAs, filetes |
| `--display` | Space Grotesk | Headings, títulos |
| `--body` | Inter | Corpo, navegação, UI |

## SEO

- Sitemap.xml automático
- Schema.org `ProfessionalService` no `<head>`
- OpenGraph + Twitter Cards
- Canonical URLs
- Redirects 301 das URLs antigas (em `vercel.json`)
