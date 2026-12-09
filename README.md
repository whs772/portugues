# Plano de estudos de português (PWA)

Checklist offline, instalável, com progresso salvo no aparelho.

## Estrutura

```
index.html
manifest.webmanifest
sw.js
icons/
```

## Publicar no GitHub Pages

1. Crie um repositório e envie todos os arquivos, mantendo `index.html` na raiz.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Abra `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

Os caminhos são relativos, então funciona dentro do subcaminho do repositório.

## Instalar

- **Android (Chrome):** menu ⋮ → Instalar app.
- **iPhone (Safari):** Compartilhar → Adicionar à Tela de Início.
- **Desktop (Chrome/Edge):** ícone de instalação na barra de endereço.

## Testar localmente

```
python3 -m http.server 8000
```

Abra `http://localhost:8000`. O service worker só funciona em HTTPS ou localhost.

## Atualizar

Depois de alterar arquivos, aumente `CACHE` em `sw.js` (`v1` → `v2`) para forçar a renovação do cache. O progresso dos estudos fica no `localStorage` de cada aparelho e não é sincronizado entre dispositivos.
