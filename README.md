# Simulador CELPIP CLB 9

Site de estudos em um único arquivo (`index.html`), sem build.

## Publicar
1. Suba `index.html` neste repositório.
2. No Netlify: Add new site > Import an existing project > GitHub > escolha este repositório.
3. Build command: vazio. Publish directory: vazio (ou `.`). Deploy.

## Contas reais (Supabase)
1. Crie um projeto em supabase.com e rode `supabase-setup.sql`.
2. Em `index.html`, preencha `SB_URL` e `SB_KEY` (chave anon) no bloco "CONTAS".
3. Em Authentication > URL Configuration, coloque o endereço do Netlify em Site URL e Redirect URLs.
