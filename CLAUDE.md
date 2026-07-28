# Moodboard Studio — contexto rápido

Este é UM dos vários aplicativos da Samanta Gomes Fashion Office. Ela tem outros 9
aplicativos em outros repositórios, e às vezes confunde qual é qual numa conversa nova.
Pra ver a lista completa e sempre atualizada de TODOS os aplicativos dela (o que está no
ar, o que precisa verificar, o que ainda não foi publicado), veja:

**https://sassagomesbatista-spec.github.io/sgo/apps.html**

Esse índice mestre vive no repositório `sgo` (arquivo `apps.html` + `CLAUDE.md`). Se ela
pedir algo que não é sobre moodboard/cartela de cores/relatórios de coleção, é bem
provável que ela queira outro repositório — confira o índice acima antes de assumir que é
aqui.

## O que este app faz

Ferramenta de moodboard para coleções de moda: cartela de cores, relatórios, cronograma,
exportação em PDF/imagem, OCR de peças. Site estático de um arquivo só (`index.html`),
sem build. Publicado em 2026-07-28 — antes só existia localmente no computador dela.

- Dados salvos em Firestore próprio (projeto `moodboard-studio-38418`, separado do
  `painel-referencias-sgo` usado pelo resto dos apps).
- Deploy: GitHub Pages deste repositório. Domínio: `moodboard.samantafashionoffice.com.br`
  (arquivo `CNAME` já configurado; verificar se o DNS na Locaweb já propagou).
- Pendência: revisar as regras de segurança do Firestore desse projeto (ela pediu
  explicitamente "um aplicativo seguro").
