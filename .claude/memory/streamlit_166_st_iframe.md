---
name: streamlit-166-st-iframe
description: "Streamlit 1.66.1 (16/12/2026): painéis em st.iframe; iframe sem atributo height, sem height=0 e com scrolling=auto — o ajuste de altura do Slideshow mede a altura desenhada"
metadata:
  type: project
---

Desde 16/12/2026 o dashboard roda no Streamlit 1.66.1 (subiu de 1.50 para aceitar o Pillow 13) e usa `st.iframe` no lugar de `streamlit.components.v1.html`, que é descontinuado (commit `927982a`).

Gotchas do `st.iframe` (confirmados no navegador):
- O iframe **não traz o atributo `height`**. O script `ajustarIframes` do `pages/01_🎬_Slideshow.py`, que encaixa os painéis acima do rodapé nas TVs, lia esse atributo e parou de agir quando o Streamlit subiu; agora usa `getBoundingClientRect().height` quando o atributo falta.
- Não aceita `height=0` (`StreamlitInvalidHeightError`): os scripts invisíveis usam `height=1`.
- Vem com `scrolling="auto"` (o `components.html` usava `scrolling=False`): o script devolve `scrolling="no"` e roda a cada segundo para pegar cada painel novo da rotação.

**Why:** sem isso os painéis rolam ou ficam por baixo do rodapé em TVs mais baixas.
**How to apply:** ao mexer nos painéis ou subir o Streamlit, testar o Slideshow no navegador com a janela reduzida (ex.: 1366×700) e medir altura e `scrolling` dos iframes; o banco local tem dados até 19/10/2026.

Realizado em Note Oficial via Claude Code.
