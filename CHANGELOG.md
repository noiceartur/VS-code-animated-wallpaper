# Changelog

## 0.0.12

- Corrige o fundo que só aparecia depois de fechar e abrir o VS Code de novo após uma atualização. A recarga automática
  acontecia, mas o VS Code instalado reaproveitava o CSS antigo do cache. Agora, a cada aplicação, o link do CSS no
  `workbench.html` ganha um `?fp=<timestamp>` novo, o que obriga a janela a ler o CSS atualizado.
- "Remover fundo" também troca esse endereço, para o fundo sumir já na recarga.
- Se o `workbench.html` não for encontrado ou tiver outro formato, o CSS é aplicado mesmo assim e aparece um aviso.

## 0.0.11

- Ícone de volta ao original da 0.0.7 (rosto com a mão, fundo preto).

## 0.0.8 a 0.0.10

- Testes de ícone com fundo transparente. Descartados na 0.0.11.

## 0.0.7

- Ícone da extensão: o rosto da personagem com a mão.
- Créditos da arte para The Muun, com autorização do autor.

## 0.0.6

- O fundo volta já na primeira abertura depois de uma atualização do VS Code. A extensão é ativada logo na
  inicialização, reaplica o CSS e recarrega a janela sozinha, uma vez. Antes era preciso abrir o VS Code duas vezes.
- Vale para todas as janelas restauradas depois da atualização, sem risco de recarregar em loop.
- Testes novos (`npm test`).

## 0.0.5

- Uma personagem só, com fumaça (7 desenhos, 20 passos) e piscada (5 poses) num ciclo de 5 s.
