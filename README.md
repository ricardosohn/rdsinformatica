# rdsinformatica.com.br

Site da RDS Informática, publicado pelo GitHub Pages em https://www.rdsinformatica.com.br/.
HTML e CSS puros: sem build, sem dependências, sem scripts de terceiros.

```
index.html                  página da empresa
lucrometro/index.html       página do Lucrômetro (extensão para Chrome)
lucrometro/privacidade.html política de privacidade (URL exigida pela Chrome Web Store)
assets/site.css             estilo de todas as páginas
assets/logo.svg             logo e favicon
404.html                    página de erro
CNAME                       domínio do GitHub Pages
robots.txt, sitemap.xml     para buscadores
```

Ver localmente: `npx serve .` (ou qualquer servidor estático) e abra http://localhost:3000.
Os links são absolutos (`/assets/...`), então abrir o arquivo direto no navegador não carrega o CSS.

Publicar: commit e push na `master`. Depois de lançar o Lucrômetro na Chrome Web Store, troque o
botão "Em breve na Chrome Web Store" em `lucrometro/index.html` pelo link da loja.
