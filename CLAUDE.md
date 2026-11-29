# strecht-midia

Hospedagem pública das imagens e vídeos dos posts do Instagram @strecht.simulados (pasta `ig/`), mais as páginas
`index.html`, `privacidade.html` e `termos.html` do GitHub Pages (https://dstrecht.github.io/strecht-midia/). Nenhum
conteúdo dos simulados fica aqui.

## Como é alimentado

- O robô do Instagram do `StrechtSimulados` (`engajamento_udemy/redes/instagram.py`) copia a mídia para
  `D:\Projetos\strecht-midia\ig` (`INSTAGRAM_MIDIA_PASTA` no `.env` de lá), faz commit "mídia: <arquivo>" e push.
- O Instagram baixa a mídia pela URL raw `https://raw.githubusercontent.com/dstrecht/strecht-midia/main/ig/<arquivo>`
  (`INSTAGRAM_MIDIA_BASE_URL`), então o arquivo precisa estar na `main` do GitHub antes da publicação.

## Cuidados

- **Não renomear o repositório nem mudar a branch `main`**: quebra a URL raw usada pelo robô e as URLs do Pages
  (o Pages não redireciona). Há um rename pendente para `StrechtSimuladosMidia`: fazer só junto com a troca do
  `INSTAGRAM_MIDIA_BASE_URL` no `.env` do StrechtSimulados.
- Não apagar arquivo de `ig/` que esteja na fila de publicação do robô (o Instagram baixa pela URL na hora de publicar).
- Antes de commit manual, `git pull`: o robô empurra direto na `main`.
- Público: nada privado aqui. Sem build, dependências ou testes.
