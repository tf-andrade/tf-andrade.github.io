# tf-andrade.github.io

Site pessoal de **Tiago Andrade**, publicado via [GitHub Pages](https://pages.github.com/).

🌐 **No ar em:** https://tf-andrade.github.io/

## Sobre

Site estático e leve, sem build e sem framework — o conteúdo já vem renderizado
no HTML (nada montado por JavaScript). O estilo é compartilhado em
[`style.css`](style.css); cada página só traz seu próprio conteúdo.

A única dependência externa é a tipografia, via Google Fonts (Newsreader,
IBM Plex Sans e IBM Plex Mono).

Páginas:

- [`index.html`](index.html) — Hero · About · Experience · Writing & Talks · Contact
- [`races.html`](races.html) — destaques de provas de triathlon e corrida
  (recordes, IRONMAN 70.3, melhores colocações)

## Como atualizar

O repositório é a fonte da verdade. Para alterar o site, edite o HTML da página
(ou o `style.css`) e publique:

```bash
git add -A
git commit -m "Atualiza o site"
git push
```

Em cerca de 1 minuto o GitHub Pages refaz o build e a mudança vai ao ar.

## Como funciona o GitHub Pages aqui

- O nome do repositório (`tf-andrade.github.io`) é especial: por isso o site
  vira a **página pessoal** na raiz do domínio, em vez de um subcaminho.
- O Pages serve a branch `main`, pasta raiz (`/`).
- HTTPS está habilitado.

## Estrutura

```
.
├── index.html   # página principal
├── races.html   # página de provas (destaques)
├── style.css    # estilos compartilhados pelas páginas
├── README.md    # este arquivo
└── CLAUDE.md    # instruções para o Claude Code
```
