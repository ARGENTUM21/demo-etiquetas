# Demo — Automação de Etiquetas

Demonstração interativa (dados 100% fictícios) de automação de etiquetas de expedição: um pedido gera as etiquetas por volume/caixa, com bloqueio de impressão duplicada.

**Ao vivo:** https://argentum21.github.io/demo-etiquetas/

## Como funciona
1. O pedido fictício nº 1042 é processado.
2. São geradas 2 etiquetas (Volume 1/Caixa A e Volume 2/Caixa B).
3. Reimprimir o mesmo pedido é bloqueado para evitar duplicidade.
4. "Simular novo pedido" avança para o próximo pedido.

Página única em HTML/CSS/JS, sem dependências. Impressão mostra só as etiquetas (CSS de print).

Projeto de portfólio de [Gianlucas Santos](https://github.com/ARGENTUM21) — automação com Python para pequenos negócios.
