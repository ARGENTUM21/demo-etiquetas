# Demo — Etiquetas de Expedição

Demonstração interativa e clicável (dados 100% fictícios) de geração de etiquetas de expedição: um pedido gera as etiquetas por volume/caixa, com bloqueio de impressão duplicada.

**Ao vivo:** https://argentum21.github.io/demo-etiquetas/

## Como funciona

1. O pedido fictício nº 1042 é processado.
2. São geradas 2 etiquetas (Volume 1/Caixa A e Volume 2/Caixa B).
3. Reimprimir o mesmo pedido é bloqueado para evitar duplicidade.
4. "Simular novo pedido" avança para o próximo pedido.

## Tecnologia

Página única em HTML, CSS e JavaScript puros, sem dependências e sem build. A impressão mostra só as etiquetas (CSS de print). Para rodar localmente, basta abrir o `index.html` no navegador.

## Licença

MIT — veja [LICENSE](LICENSE).

Projeto de portfólio de [Gianlucas Santos](https://github.com/ARGENTUM21) — automação de processos para pequenos negócios.
