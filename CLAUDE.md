# CLAUDE.md

Instruções para o Claude Code ao trabalhar neste repositório.

## O que é este projeto

Site pessoal de Tiago Andrade, hospedado no GitHub Pages em
https://tf-andrade.github.io/. Site estático de poucas páginas, **sem build e sem
framework**. Essencialmente sem JavaScript — a única exceção é um mini-script
inline que preenche o ano do rodapé (`#year`) com o ano corrente.

## Arquitetura

- Páginas HTML na raiz: `index.html` (principal) e `races.html` (destaques de
  provas de triathlon/corrida). O CSS é compartilhado em `style.css`, linkado no
  `<head>` de cada página — edite o estilo lá, não inline. Não há pasta de
  assets nem package.json. O conteúdo já vem renderizado no HTML (o único JS é o
  mini-script do ano no rodapé).
- Nav: a marca leva à home; em `races.html` os links do menu apontam para
  `index.html#secao`, e o link ativo recebe a classe `.active`.
- Tema claro. O design usa variáveis CSS definidas em `:root`. Reaproveite essas
  variáveis (`--accent` é a cor de destaque terracota `#b1502f`; além de `--bg`,
  `--ink`, `--body`, `--muted`, `--line`, etc.) em vez de cores fixas.
- Tipografia em três famílias do Google Fonts, carregadas por um único `<link>`
  no `<head>`: **Newsreader** (serifada, para títulos/leads), **IBM Plex Sans**
  (corpo) e **IBM Plex Mono** (rótulos/eyebrows). Expostas como `--serif`,
  `--sans`, `--mono`. Esta é a única dependência externa do site.
- Layout: container `.wrap` central de `max-width: 1080px`. Cada seção usa
  `.section-grid` (grid de duas colunas: rótulo de 200px + conteúdo) separada
  por `border-top`.
- Responsivo: breakpoints em `@media (max-width: 720px)` (colunas viram uma só)
  e `@media (max-width: 480px)` (esconde os links do nav).

## Convenções

- CSS compartilhado vai em `style.css`; cada página traz só seu conteúdo. Não
  volte a embutir `<style>` nas páginas sem o usuário pedir.
- Ao adicionar conteúdo, siga o padrão das seções/classes existentes
  (`.section-grid`, `.eyebrow`, `.exp-item`, `.row`, `.contact-row`, e na página
  de provas `.pb` / `.race-item`).
- Velocidade e peso são prioridade do usuário: mantenha o HTML enxuto e **não
  introduza React, frameworks ou bundlers**. Evite novas dependências externas
  (CDNs etc.) sem alinhar antes.
- Texto da interface está em inglês; comentários e PR/commits podem ser em
  português (o usuário é brasileiro).

## Dados da página de provas

O conteúdo de `races.html` foi curado a partir da planilha do Claude "Provas de
Andrade — base e ranking" (aba `Ranking`), que é a base completa das provas. A
página mostra só destaques traduzidos para inglês; a planilha tem muito mais
(todas as categorias e parciais). Para atualizar as provas, a fonte é a planilha.

## Como publicar

O deploy é automático via GitHub Pages a partir da branch `main` (pasta raiz).
Para publicar uma mudança:

```bash
git add -A
git commit -m "Descrição da mudança"
git push
```

O Pages refaz o build em ~1 minuto. Não há etapa de build manual.

## Verificação

Para conferir uma alteração antes de publicar, sirva a pasta localmente (ex.:
`python3 -m http.server`) e abra a página — assim o `style.css` compartilhado
carrega. Não há processo de build.
