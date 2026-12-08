# Site do SpellYou

Site estático (HTML + CSS, sem build). Arquivos:

- `index.html`: página inicial (recursos, telas de exemplo, aviso "só Android", privacidade, doação por Pix, perguntas, link da Play)
- `privacidade.html`: política de privacidade (atualizada em 07/12/2026 com o backup em .zip e as doações)
- `estilo.css`, `img/` (favicon e ícones)

## Configurar o Pix

No fim de `index.html`, preencha o bloco `PIX` (chave, nome até 25 letras e cidade até 15 letras, sem acentos).
O QR code e o "Pix copia e cola" são gerados no navegador a partir desses dados, no padrão BR Code do Banco Central.
Teste lendo o QR no app do seu banco antes de divulgar.

## Publicar no GitHub Pages (gratuito)

1. Crie um repositório público, por exemplo `spellyou-site`, e envie o conteúdo desta pasta para a raiz.
2. No repositório: Settings > Pages > Source: "Deploy from a branch", branch `main`, pasta `/ (root)`.
3. O site fica em `https://SEU-USUARIO.github.io/spellyou-site/` e a política em `.../privacidade.html`.
4. Troque a URL da política no Play Console (Conteúdo do app > Política de privacidade) para essa nova página.
