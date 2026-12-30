# ThiagoduCortes — Site Oficial

Site responsivo da barbearia **ThiagoduCortes** (Av. da Integração, Jardim Atlântico, Olinda - PE), otimizado para SEO, desempenho e pronto para publicação no **GitHub Pages** ou **Cloudflare Pages**.

## Arquivos do repositório
- `index.html` — página principal com SEO, Open Graph, JSON-LD (`BarberShop`), URL canônica, agendamento rápido por WhatsApp, tabela de cortes, horários e mapa interativo.
- `sitemap.xml` — mapa do site para indexação no Google Search Console.
- `robots.txt` — instruções para robôs de busca apontando para o sitemap.
- `.nojekyll` — garante publicação direta no GitHub Pages.
- `assets/` — imagens comprimidas em **WebP** e **JPEG progressivo** (`barbearia-thiagoducortes-olinda.*` e `ferramentas-corte-barbearia.*`).

## Se usar outro domínio (ex.: `seu-usuario.github.io/thiagoducortes/`)
Troque `https://thiagoducortes.com.br/` pelo endereço final publicado nestes 3 arquivos:
1. `index.html` (`canonical`, `og:url`, `og:image` e JSON-LD)
2. `sitemap.xml` (`<loc>`)
3. `robots.txt` (`Sitemap:`)
