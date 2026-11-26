# INDÔMITO — Nosduh MC · Landing page

Landing page de pré-lançamento/lançamento do álbum **INDÔMITO**, em arquivo único
(`index.html`), sem backend e sem dependências de build.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `indomito-landing`).
2. Envie este arquivo:
   ```bash
   git remote add origin https://github.com/SEU_USUARIO/indomito-landing.git
   git branch -M main
   git push -u origin main
   ```
3. No GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`**.
4. A página ficará no ar em `https://SEU_USUARIO.github.io/indomito-landing/`.

## Onde editar (objeto `ALBUM_CONFIG`, no início do `<script>`)

| O que | Campo |
|---|---|
| Data de lançamento | `releaseDate` (ISO, fuso `-03:00`) |
| MP3 das prévias / faixas completas | `tracks[n].previewUrl` / `tracks[n].fullUrl` (vazio = som sintetizado de demonstração, 0:45) |
| Automação do Instagram (DM) | `instagramDmAutoUrl` (vazio = passo oculto) |
| Capa do álbum | `coverImageUrl` (vazio = capa provisória embutida) |
| Títulos, feats, durações | `tracks[n].title` / `feat` / `duration` |
| Links de pré-save/streaming | `platforms[n].url` (`#` = "em breve") |
| Redes sociais | `social.instagram` / `youtube` / `tiktok` / `spotify` (vazio = ícone oculto) |
| Ficha técnica | `techSheet` |

## Testar o modo "lançado"

Abra a página com `?preview=released` na URL (ex.:
`index.html?preview=released`) ou mude `forceReleased` para `true`.

## Observações

- O formulário "Quero ser avisado" salva no navegador (`localStorage`).
  Para receber os contatos de verdade, troque o handler de submit por um
  `fetch()` para seu endpoint (Formspree, Google Forms, API própria) —
  há um comentário no código indicando onde.
- As fontes são carregadas do Google Fonts; para uso 100% offline,
  baixe os arquivos `.woff2` e ajuste os `@font-face`.
- MP3s: coloque os arquivos na mesma pasta (ou em `audio/`) e aponte
  `previewUrl`/`fullUrl` para os caminhos relativos.
